# NekoTier-VPN-LAN  v0.10.r7.alpha

```
nekotier             图形界面
nekotier --web       只跑 Web 控制台（无窗口，适合服务器）
nekotier --version
nekotier --shot x.png  渲染一帧截图（开发用）
```

* 以上是命令行运行的参数
* 此项目遵循MITNC-1.0 ```MIT + NO CLAUDE License``` 协议，本猫主张**拒绝**Claude小姐使用本项目的**任何代码**

![图片](doc/main01.png)

------

>节点化作星座，猫又双尾，挑灯识途；    
一尾点灯，一尾指路。


------------------
  


*用 **EasyTier 命令行内核** 组网的桌面客户端：自绘深色界面 + 内置 Web 控制台 + 可换内核目录。*

- 内核：`core/easytier-core`（EasyTier 2.6.4 官方二进制，四平台各一份）
- 界面：Rust。**单个可执行文件、零运行时依赖**（不需要 Electron / WebView / .NET）
- 控制台：程序内置 HTTP 服务，浏览器里改配置、看节点、看日志
- 目标平台：

| 目标平台架构 | ARM64 | AMD64 | RISC-V |
| ------------ | ----- | ----- | ------ |
| Windows      | Yes   | Yes   | No     |
| Linux        | Yes   | Yes   | Yes    |


**顺带一提，图形界面适配Ubuntu22.04及更高版本**

## 本猫为什么要重复造轮子
- 现有同内核应用软件
  - 总是依赖各种高版本运行时
  - 对ARM64和RISC-V架构没有支持

- 现有其他同类软件
  - 握手服务器距离遥远，
  - p2p隧道打通概率太低，
  - 尤其做不到去中心化组网

## 特性

|项目 |介绍 |
|---|---|
| 状态卡 | 电源按钮（连接/断开）、本机名、虚拟 IP、「在线/离线」胶囊 |
| 节点列表 | 每个节点两行：第一行是状态圆点（直连绿 / 中继黄 / 延迟 >100ms 黄 / >300ms 红）+ 主机名 + 虚拟 IP；第二行是 ping · 连接种类（p2p·tcp / 中继2跳·udp）· 上下行瞬时速度。悬停看丢包、NAT、ID |
| 菜单 | 系统 / 网络(N) / 帮助(H)，可用键盘 Alt 导航；「系统 → 以管理员身份重启」可提权运行（TUN 需要） |
| 托盘（仅 Windows） | 左键单击显示主窗口；右键菜单：启动/断开、重启内核、以管理员身份重启、打开配置文件夹、复制 Web 地址、连接设置、退出 |
| 程序图标 | 能看出来用的是Rust |
| 单实例 | 重复双击只会亮出已运行的窗口，不会开出第二份；「以管理员身份重启」的接替进程不受此限制 |
| 节点行 | 绿色/黄色/红色圆点 + 主机名 + 虚拟 IP + ping + 连接种类 + ↓↑ 速度，列宽按内容自适应对齐 |
| Web 控制台 | 改配置、启停内核、看节点和内核日志；端口可改，0 = 自动挑空闲端口 |
| 配置兜底 | 首次运行自动在 `core/` 生成 `nekotier.toml` 和 `easytier.toml`，删了会重建 |
| 内核托管 | 自动拉起 / 优雅停止 / 崩溃重试（1s→2s→4s→…最多 5 次） |
| 日志 | 捕获内核 stdout/stderr，界面里实时看、可复制 |

* 理论上可以和纯命令行版Easytier混用


## 配置

### core/nekotier.toml（应用设置）

```toml
web_enabled = true          # 是否启动 Web 控制台
web_bind = "127.0.0.1"      # 改成 0.0.0.0 局域网才能访问
web_port = 0                # 0 = 每次启动自动挑空闲端口
rpc_port = 0                # 内核管理口，0 = 自动
auto_start = false          # 打开软件就连接
auto_restart = true         # 内核挂了自动重连
window_width = 430.0
window_height = 520.0
```

### core/easytier.toml（内核配置，EasyTier 原生格式）

```toml
hostname = "orangepi4pro"
instance_id = "……"           # 首次运行生成，别手改
dhcp = true                  # 自动分配虚拟 IP；也可以写死 ipv4 = "10.144.144.1/24"
listeners = ["tcp://0.0.0.0:11010", "udp://0.0.0.0:11010"]

[network_identity]
network_name = "nekomata-233"
network_secret = "nekomata-233"

[[peer]]
uri = "tcp://103.236.88.53:64499"

[[proxy_network]]            # 可选：把本机局域网分享给虚拟网里的设备
cidr = "192.168.99.0/24"

[flags]
no_tun = true
```

默认模板是**中性**的：不会预填任何人的网络名、密码和种子节点（v0.10.r1 里预填过一套示例，
r2 起已去掉）。字段旁边都写了填写规范，比如种子节点必须带 `tcp://` / `udp://` 前缀，
漏写时保存会自动补 `tcp://` 并提示补了几处。

`nekotier.toml` 只由本程序读写；`easytier.toml` 是 EasyTier 自己的格式，可以直接拿官方的示例改。
界面里保存会重写成不带注释的干净 TOML，想留注释就手动编辑。

## 端口说明

所有端口都能改，`0` 表示自动：

| 端口 | 位置 | 说明 |
|---|---|---|
| Web 控制台 | `nekotier.toml: web_port` | 默认自动挑，启动日志和「关于」里能看到实际地址 |
| 内核 RPC | `nekotier.toml: rpc_port` | 只监听 `127.0.0.1`，GUI / Web 用它管内核 |
| 网卡监听 | `easytier.toml: listeners` | 默认 tcp/udp 11010，冲突就换成别的 |

## Linux 上用 TUN（需要 root）的三条路

1. **不创建 TUN（默认）**：`no_tun = true` + `[[proxy_network]]` 子网代理。
   普通用户直接跑，别人能通过虚拟网访问你分享的局域网；代价是本机不能直接访问虚拟网里别人的 IP。
2. **只给内核提权**（一次性）：
   ```bash
   sudo setcap cap_net_admin,cap_net_raw+ep core/easytier-core
   ```
   之后普通用户也能建 TUN。缺点是升级内核要重新 setcap。
3. **整个程序 sudo 跑**：`sudo ./NekoTier`。最省事，但 GUI 以 root 运行。

Windows 上建 TUN 需要管理员权限，右键「以管理员身份运行」即可；无 TUN 模式不需要。

## Web 控制台

程序启动时自动打开（`web_enabled = true`），地址形如 `http://127.0.0.1:54321/`。

- 菜单「系统 → 打开 Web 控制台」直接唤起浏览器
- 可以改网络名/密码/节点/监听/子网代理/端口；**保存只写配置文件，不会自动重启内核**，
  需要生效时用「系统 → 重启内核」或设置窗口里的「重启内核」按钮
- 也能启停内核、看在线节点和内核日志
- 只监听回环地址；要手机/别的设备访问就把 `web_bind` 改成 `0.0.0.0`（没有密码保护，注意只在可信网络里开）

## 命令行

```
nekotier             图形界面
nekotier --web       只跑 Web 控制台（无窗口，适合服务器）
nekotier --version
nekotier --shot x.png  渲染一帧截图（开发用）
```

## 已知限制

- 托盘只在 Windows 提供；Linux 没有托盘，关窗即退出（保持两个平台行为一致）
- 关闭窗口 = 退出程序，没有「最小化到托盘常驻」
- 通知区/任务栏图标在 Linux 上由桌面环境决定
- 界面文字目前只有中文
- Web 控制台没有登录密码
