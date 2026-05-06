# ROS 2 Jazzy Jalisco 安装记录

## 环境信息

- **操作系统**: Ubuntu 24.04.3 LTS (Noble Numbat)
- **架构**: x86_64
- **WSL**: 是
- **安装日期**: 2026-05-06
- **ROS 2 发行版**: Jazzy Jalisco

## 安装步骤

### 1. 安装前置依赖

```bash
sudo apt update
sudo apt install -y curl
```

### 2. 安装开发工具

```bash
sudo apt install -y python3-rosdep python3-colcon-common-extensions
```

> `ros-jazzy-desktop` **不会**自动安装 `rosdep` 和 `colcon`，需要手动安装。

#### 初始化 rosdep

```bash
sudo rosdep init
rosdep update
```

> `rosdep` 用于根据 `package.xml` 自动安装系统依赖，构建工作空间前必须先初始化。国内网络环境可能需要代理（参考下方问题 3）。

### 3. 添加 ROS 2 仓库

```bash
# 下载并安装 ROS 2 GPG 密钥
sudo curl -sSL https://raw.githubusercontent.com/ros/rosdistro/master/ros.key -o /usr/share/keyrings/ros-archive-keyring.gpg

# 添加 ROS 2 apt 仓库
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/ros-archive-keyring.gpg] http://packages.ros.org/ros2/ubuntu $(. /etc/os-release && echo $UBUNTU_CODENAME) main" | sudo tee /etc/apt/sources.list.d/ros2.list > /dev/null

# 更新 apt 索引
sudo apt update
```

### 4. 安装 ROS 2 Jazzy Desktop

```bash
sudo apt install -y ros-jazzy-desktop
```

> `ros-jazzy-desktop` 包含 ROS Base + RViz + 可视化工具 + 演示教程

### 5. 配置环境

将以下行添加到 `~/.bashrc`：

```bash
source /opt/ros/jazzy/setup.bash
```

### 6. WSL GUI 配置

**检查 WSLg 是否可用：**

```bash
ls /mnt/wslg/   # 有输出则已启用
```

若已启用 WSLg，`rviz2` 等 GUI 工具可直接运行，无需额外配置。

**若无 WSLg**（WSL 1 或旧版 WSL 2），需在 Windows 端安装 X Server（VcXsrv / GWSL），WSL 端设置 DISPLAY：

```bash
# 注意：WSL 2 中 Windows 宿主机 IP 是默认网关地址，而非 /etc/resolv.conf 中的 nameserver
GATEWAY=$(ip route | grep default | awk '{print $3}')
echo "export DISPLAY=$GATEWAY:0" >> ~/.bashrc
source ~/.bashrc
```

> WSL 2 使用 NAT 虚拟网络。`/etc/resolv.conf` 中的 nameserver 是虚拟 DNS 解析器，不接受 TCP 连接。Windows 宿主机在 WSL 中的真实 IP 是 `ip route` 显示的 default gateway。

## 验证安装

```bash
# 检查 ROS 2 是否可用
source /opt/ros/jazzy/setup.bash
ros2

# 测试 talker 节点（在一个终端）
ros2 run demo_nodes_cpp talker

# 测试 listener 节点（在另一个终端）
ros2 run demo_nodes_cpp listener

# 测试 GUI 工具
rviz2

# 验证开发工具
which colcon      # /usr/bin/colcon
which rosdep       # /usr/bin/rosdep
rosdep --version   # 0.26.0+
```

## 常用命令速查

| 命令 | 说明 |
|------|------|
| `ros2 pkg list` | 列出所有已安装的包 |
| `ros2 pkg create <name>` | 创建新包 |
| `ros2 run <pkg> <node>` | 运行节点 |
| `ros2 topic list` | 列出所有 topic |
| `ros2 topic echo <topic>` | 监听 topic 消息 |
| `ros2 node list` | 列出所有节点 |
| `rviz2` | 启动 RViz 可视化 |
| `colcon build` | 编译 ROS 2 工作空间 |
| `ros2 launch <pkg> <launch_file>` | 启动 launch 文件 |

## 目录结构

- **ROS 2 安装路径**: `/opt/ros/jazzy/`
- **工作空间建议路径**: `~/ros2_ws/`

## 遇到的问题与解决方法

### 问题 1：dpkg 被中断

**现象**：执行 `sudo apt install ros-jazzy-desktop`（或其他 apt 命令）时报错：

```
E: dpkg was interrupted, you must manually run 'sudo dpkg --configure -a' to correct the problem.
```

**原因**：上次某个 apt/dpkg 操作被非正常终止（Ctrl+C、SSH 断开、系统崩溃等），导致 dpkg 锁文件或事务状态停留在"未完成"状态。此时 apt 检测到上一个事务尚未提交，拒绝执行新操作。

**解决**：

```bash
sudo dpkg --configure -a
```

这会让 dpkg 完成之前中断的所有包的配置步骤，释放锁之后即可正常使用 apt。

> **注意**：如果在 WSL 中执行 `sudo dpkg --configure -a` 时卡住不动，可能是 dpkg 在等待某个包的交互式输入（如 grub 配置、时区选择）。可以按 `Ctrl+C` 终止，然后单独安装目标包。

---

### 问题 2：tee 管道重定向导致源列表文件内容错误

**现象**：执行添加 ROS 2 仓库的命令后，`apt update` 报错 "Malformed entry"。检查 `/etc/apt/sources.list.d/ros2.list` 发现文件内容不是仓库地址，而是之前输入的 sudo 密码明文。

**场景还原**：

用户试图一键执行多条命令，像这样：

```bash
echo "<sudo密码>" | sudo -S echo "deb [arch=...] http://... main" | sudo tee /etc/apt/sources.list.d/ros2.list
```

**原因**：shell 管道 `|` 会将**左侧命令的 stdout** 传递给右侧命令的 stdin。在这个多管道链条中：

1. `echo "密码"` 的输出流向了 `sudo echo "deb ..."`
2. `sudo echo "deb ..."` 的输出流向了 `sudo tee`  
3. `sudo tee` 把接收到的内容写入了目标文件

但 `sudo echo` **没有输出**（管道连接的其实是 `echo "密码"` 的 stdout），最终写入文件的是第一段管道的残余数据——即 sudo 密码。

**解决**：使用 `sudo bash -c '...'` 将多步操作包裹在单个 sudo 子 shell 中执行，避免管道跨越 sudo 边界：

```bash
sudo bash -c 'echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/ros-archive-keyring.gpg] http://packages.ros.org/ros2/ubuntu $(. /etc/os-release && echo $UBUNTU_CODENAME) main" > /etc/apt/sources.list.d/ros2.list'
```

或者按官方文档逐步执行，每次只用一个管道。

---

### 问题 3：rosdep init / update 网络超时

**现象**：执行 `sudo rosdep init` 时超时报错：

```
ERROR: Rosdep experienced an error: The read operation timed out
```

再执行 `rosdep update` 时提示未初始化：

```
ERROR: no sources directory exists on the system meaning rosdep has not yet been initialized.
```

**原因**：`sudo rosdep init` 需要从 GitHub（`raw.githubusercontent.com`）下载 rosdep 的默认 sources list 文件（约 2 KB），`rosdep update` 也需要从 GitHub 拉取 rosdistro 索引。国内网络下 GitHub 连接不稳定，rosdep 内置下载超时（约 10 秒）不足以建立连接。

**排查过程**：

1. 检查判断是否需要通过代理翻墙访问 GitHub。
2. WSL 2 中访问 Windows 宿主机服务时，发现 `/etc/resolv.conf` 中的 nameserver IP 不接受 TCP 连接——该 IP 是 WSL 虚拟 DNS 解析器，并非 Windows 宿主机地址。
3. 通过 `ip route | grep default` 获取默认网关地址，这才是 Windows 在 WSL 虚拟网络中的真实 IP。
4. 用 `nc -zv <网关IP> <代理端口>` 验证端口可达。
5. 用 `curl -x http://<网关IP>:<代理端口> httpbin.org/ip` 验证代理可用。

> **关键认知**：在 WSL 2 中访问 Windows 宿主机上的服务，必须使用默认网关 IP（`ip route default`），而非 `/etc/resolv.conf` 中的 nameserver。

**解决**：

```bash
# 获取 Windows 宿主机在 WSL 中的网关 IP
GATEWAY=$(ip route | grep default | awk '{print $3}')

# 方式一：手动下载 rosdep sources 文件（绕过 rosdep init 的网络问题）
sudo mkdir -p /etc/ros/rosdep/sources.list.d
echo '<sudo密码>' | sudo -S bash -c "export https_proxy=http://$GATEWAY:<代理端口> && curl -sSL --connect-timeout 30 https://raw.githubusercontent.com/ros/rosdistro/master/rosdep/sources.list.d/20-default.list -o /etc/ros/rosdep/sources.list.d/20-default.list"

# 方式二：如网络顺畅，直接用 rosdep init
# sudo rosdep init

# rosdep update 也需要代理
export https_proxy="http://$GATEWAY:<代理端口>"
export http_proxy="http://$GATEWAY:<代理端口>"
rosdep update
```

---

### 问题 4：ros-jazzy-desktop 安装超时

**现象**：执行 `sudo apt install -y ros-jazzy-desktop` 时长时间无输出后失败，报错类似：

```
E: Sub-process /usr/bin/dpkg returned an error code (1)
```

或安装脚本本身设置了 600s 超时，到期直接中断。

**原因**：`ros-jazzy-desktop` 是一个元包，依赖链包含约 **300 个包**，总下载量约 **1-2 GB**。在网速不稳定的环境下：

- 部分 `.deb` 包下载超时（单包重试也会累积时间）
- 解包和配置步骤（postinst 脚本）耗时较长
- 如果之前有残留的未完成 dpkg 事务（见问题 1），会进一步延长处理时间

**解决**：

```bash
# 1. 先清理残留的 dpkg 状态
sudo dpkg --configure -a

# 2. 修复可能的中断安装
sudo apt install -f

# 3. 再次安装（apt 会自动跳过已下载/已配置的包，从断点继续）
sudo apt install -y ros-jazzy-desktop
```

如果仍然超时，可以分批安装减小单次事务规模：

```bash
# 先安装核心依赖
sudo apt install -y ros-jazzy-ros-base
# 再安装可视化组件
sudo apt install -y ros-jazzy-desktop
```

## 已安装工具验证

| 工具 | 状态 |
|------|------|
| `rosdep` | 已安装并初始化 |
| `colcon` | 已安装 |
| `rviz2` | 已安装（`/opt/ros/jazzy/bin/rviz2`） |
| WSLg | 已启用 |

## 备注

- 每次打开新终端时 `~/.bashrc` 会自动 source ROS 2 环境
- 如需卸载：`sudo apt remove ros-jazzy-* && sudo apt autoremove`
- `rosdep` 每次 `update` 都可能需要代理；可通过 `export https_proxy=...` 或写入 `~/.bashrc` 持久化
