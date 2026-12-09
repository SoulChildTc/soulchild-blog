# Prometheus抓取kubelet超时排查：从网络怀疑到containerd僵尸task

<!--more-->

### 1. 现象

Prometheus 的 targets 页面里，只有一个 target 报错：

```
Get "https://192.168.124.103:10250/metrics": context deadline exceeded
```

集群三个节点：

```
k8s-master-01   192.168.124.100
k8s-node1       192.168.124.103
k8s-node2       192.168.124.104
```

出问题的是 `.103` 的 kubelet，另外两个节点的 kubelet target 正常。而我本机 curl 这个地址是不超时的。

`context deadline exceeded` 说明是超时，不是证书错误、不是 401、不是连接被拒。这个区别很重要，后面的排查全靠它来分层。

### 2. 第一轮：先排除网络

第一反应是网络：跨节点路由不通，或者有 NetworkPolicy 拦住了。

在两个节点上各起一个 netshoot pod，直接 curl 目标：

```bash
kubectl -n monitoring run nettest --rm -it --restart=Never \
  --image=nicolaka/netshoot \
  --overrides='{"spec":{"nodeName":"k8s-node2"}}' \
  -- curl -vk --max-time 8 https://192.168.124.103:10250/metrics -o /dev/null
```

node2 的 pod 访问 `.103:10250` 成功，返回 401（没带 token）。node1 的 pod 访问自己的 NodeIP 也一样。

401 瞬间返回，说明网络是通的：路由、NetworkPolicy、CNI、kubelet 监听都正常。

网络层排除。

### 3. 关键分水岭：只有带 token 的 /metrics 慢

401 返回快，但不代表 `/metrics` 快。kubelet 在鉴权失败时直接返回，**根本不会进入指标采集逻辑**。真正的 scrape 是鉴权通过后才开始工作。

用 Prometheus 自己的 ServiceAccount 起一个 pod，带上真实 token 复现：

```bash
kubectl -n monitoring run nettest2 \
  --image=nicolaka/netshoot \
  --overrides='{"spec":{"nodeName":"k8s-node2","serviceAccountName":"prometheus-k8s"}}' \
  --command -- sleep 3600
```

在 pod 里：

```bash
TOKEN=$(cat /var/run/secrets/kubernetes.io/serviceaccount/token)

curl -sk --max-time 20 -H "Authorization: Bearer $TOKEN" \
  https://192.168.124.103:10250/metrics -o /dev/null \
  -w 'node1 code=%{http_code} time=%{time_total} size=%{size_download}\n'

curl -sk --max-time 20 -H "Authorization: Bearer $TOKEN" \
  https://192.168.124.104:10250/metrics -o /dev/null \
  -w 'node2 code=%{http_code} time=%{time_total} size=%{size_download}\n'
```

结果：

```
node1 code=000 time=20.002598 size=0
node2 code=200 time=2.078023 size=217572
```

node1 20 秒超时、0 字节；node2 2 秒返回 217KB。

同一路径、同一 token，只有 node1 慢，所以不是 Prometheus 配置、RBAC 或网络问题。

再单独打 `metrics/cadvisor`：

```bash
curl -sk --max-time 8 -H "Authorization: Bearer $TOKEN" -o /dev/null \
  -w 'code=%{http_code} time=%{time_total}\n' \
  https://192.168.124.103:10250/metrics/cadvisor
```

```
code=200 time=0.170173
```

cAdvisor 那套采集是好的，**只有 kubelet 自己的 `/metrics` 慢**。两者采集链路不同：`metrics/cadvisor` 直接导出 cAdvisor 的内存缓存，`/metrics` 会在请求时实时调用 CRI 统计。

放宽超时再测一次：

```bash
curl -sk --max-time 120 -H "Authorization: Bearer $TOKEN" \
  https://192.168.124.103:10250/metrics -o /tmp/m103 \
  -w 'code=%{http_code} time=%{time_total} size=%{size_download}\n'
```

```
code=200 time=39.387905 size=226412
```

不是死锁，是**慢**。39 秒，返回体大小和 node2 差不多（226KB vs 217KB），说明指标数量没有异常，是有东西在等。

### 4. 从 kubelet 日志定位

现场是 kubelet，先翻它的日志：

```bash
journalctl -u kubelet --since "2026-12-09 18:00" --until "2026-12-09 19:30" \
  | grep -iE 'stats|containerd|timeout|error'
```

翻到这一段：

```
Dec 09 18:28:38 k8s-node1 kubelet[9628]: E1209 18:28:38.863325 9628 remote_runtime.go:1063]
"ListContainerStats with filter from runtime service failed" err="rpc error: code = NotFound
desc = failed to convert to cri containerd stats format: failed to decode container metrics for
"b6ff8259...": failed to obtain cpu stats: ... failed to get container ID: b6ff8259...: not found"
```

报错说明 kubelet 取容器统计失败,错误里带 containerID。问题出在 kubelet 调用 containerd stats 这条链路。

先去 containerd 侧核实。

### 5. containerd 侧：PID 为 0 的僵尸 task

看 containerd 日志（kubelet 日志里的 containerID 和这里不一定一样，失败的容器不止一个）：

```bash
journalctl -u containerd --since '1 hour ago' | grep -iE 'error|failed' | tail -20
```

关键几条：

```
msg="collecting metrics for 4948e431..." error="ttrpc: closed: unknown"

ListContainerStats failed  error="rpc error: code = NotFound desc = failed to convert
to cri containerd stats format: failed to decode container metrics for "9a7cc7c9...":
failed to obtain cpu stats: ... failed to get container ID: 9a7cc7c9...: not found"
```

`ttrpc: closed` 是 shim 连接断了，`not found` 是拿不到容器进程。然后直接测 containerd：

```bash
time timeout 20 crictl stats >/dev/null
```

20 秒超时没返回——和 kubelet 的现象完全一致。

再往下用 `ctr` 看真实的 task 状态：

```bash
ctr -n k8s.io tasks ls | awk 'NR==1 || $3!="RUNNING"'
```

```
TASK                                                                PID  STATUS
8939e96a727f9d4539179c6923506ba6f630abc13820fc1efc006f03d4d99c36    0    UNKNOWN
```

`PID 0` + `UNKNOWN`：这个 task 已经没有真实进程，托管它的 shim 也联系不上，但容器记录还挂在 containerd 里。

对照 `crictl ps`，这个 sandbox 对应的容器显示的是 `Running`：

```
4948e431...  ...  2 days ago  Running  argocd-server  ...  8939e96a...  argocd-server-5b69986577-2rvs6
```

这就是问题所在：**CRI 层显示 Running，containerd 底层 task 已经死了**。kubelet 每次采 stats 都要去问这个容器，containerd 去问 shim 拿不到，就卡住几十秒。

K8s 里这个 pod 也是 `1/1 Running`，看不出异常。

### 6. 修复

先删 pod。Deployment 会立刻建新的，正在删除的旧 pod 不算可用副本，所以新 pod Ready 之后再折腾底层也不影响服务：

```bash
kubectl -n argocd delete pod argocd-server-5b69986577-2rvs6
```

但这里 delete 会一直卡住——kubelet 要去停这个沙箱，而 shim 已经不响应了。

shim 进程本身还活着，只是卡死：

```bash
ps -ef | grep 8939e96a | grep -v grep
```

```
root  17116  1  0 Dec07 ?  00:04:54 /usr/bin/containerd-shim-runc-v2 \
  -namespace k8s.io -id 8939e96a... -address /run/containerd/containerd.sock
```

先试优雅停止，都是超时：

```bash
crictl stopp 8939e96a...   # DeadlineExceeded
crictl rmp  8939e96a...    # pod sandbox is running, please stop it first
```

直接杀 shim，让 containerd 回收 task：

```bash
kill -9 17116
ctr -n k8s.io tasks ls | grep 8939e96a || echo TASK_GONE
```

```
TASK_GONE
```

task 没了，之前卡住的 delete 也随之完成。

验证：

```bash
time timeout 20 crictl stats >/dev/null
```

从 20 秒超时变成 1.3 秒。

```bash
curl -sk --max-time 30 -H "Authorization: Bearer $TOKEN" \
  https://192.168.124.103:10250/metrics -o /dev/null \
  -w 'code=%{http_code} time=%{time_total}\n'
```

```
code=200 time=0.232264
```

39 秒降到 0.23 秒，Prometheus 的 target 自己恢复。

事后在 Prometheus 里复查 `scrape_duration_seconds{job="kubelet"}`：

```
node1 18:29 - 19:04  10.0s   （等于 scrape_timeout，整个故障期都在超时）
node1 19:05 之后     0.0xs    （正常）
```

和杀 shim 的时间点对得上。

### 7. ctr 和 crictl 的分工

僵尸 task 只有 `ctr` 看得出来，`crictl` 看不出来。

- `crictl` 走 CRI，只有抽象状态，`Running` 就是 `Running`
- `ctr` 直接问 containerd，能看到容器记录、task、shim

```bash
ctr namespaces ls              # containerd 命名空间
ctr -n k8s.io containers ls    # K8s 容器记录（含已退出）
ctr -n k8s.io tasks ls         # 运行中的 task，有 PID
```

两个注意点：

1. 必须带 `-n k8s.io`，不带查的是 `default`，永远是空的
2. 一个 task = 一个容器进程（含 pause），N 个业务容器就是 N+1 个 task。pause 容器的 ID 就是 `crictl ps` 里的 `POD ID` 那列，容易看混

`ctr -n k8s.io tasks ls` 和 `crictl ps -a` 对不上，就是记录和进程脱节。

### 8. 复盘

**结论**：node1 上一个 pod 的 pause 沙箱 shim 卡死，task 变成 `UNKNOWN/PID 0`，但容器记录还在。containerd 的 `ListContainerStats` 每次都要处理这条僵尸记录，导致阻塞。kubelet 的 `/metrics` 依赖 `ListContainerStats`，于是采集被拖到 39 秒，超过 Prometheus 的 `scrape_timeout`，报 `context deadline exceeded`。

**几条经验**：

1. 看到 `context deadline exceeded`，先分清是"连不上"还是"连上了但慢"。不带 token 的 401 秒回，只证明进程活着，不证明采集正常。
2. `metrics/cadvisor` 快、`metrics` 慢，是很有用的分水岭：前者走 cAdvisor，后者走 kubelet 自己的 collector（含 CRI 统计）。
3. `crictl` 显示 Running 不代表进程还在，用 `ctr -n k8s.io tasks ls` 对一遍。
4. containerd 1.6.9 对死 shim 的 stats 处理有已知问题，建议升级到 1.6 最新补丁或 1.7。


---

> 作者: [SoulChild](https://www.soulchild.cn)  
> URL: https://www.soulchild.cn/post/796818587/  

