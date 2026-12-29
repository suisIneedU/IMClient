# IMClient

IMClient 是一个用 C++11 和 Qt Widgets 编写的 Windows 即时通信客户端。它通过 Winsock 2 建立 TCP 连接，配合 [IMServer](https://github.com/suisIneedU/IMServer) 完成账号注册、好友管理和一对一聊天。

## 主要功能

- **注册与登录**：使用手机号、昵称和密码注册，使用手机号和密码登录。
- **添加好友**：按昵称发送好友申请，对方可以接受或拒绝。昵称不存在或对方离线时，客户端会显示提示。
- **联系人列表**：显示好友的头像、昵称和个性签名。好友下线后，头像变为黑白。
- **一对一聊天**：点击好友头像打开独立会话窗口。消息按发送者和时间显示，收到新消息时会自动显示对应窗口。

## 快速开始

### 1. 准备开发环境

本项目使用 qmake 构建，已在 Windows 上使用 Qt 5.12.11 和 MinGW 7.3 64 位编译通过。需要 Qt Core、Gui、Widgets 模块，工程文件已配置链接 Windows 的 `Ws2_32` 库。

```bash
git clone https://github.com/suisIneedU/IMClient.git
cd IMClient
```

### 2. 配置服务端连接

客户端启动时会立即连接服务端。请先配置并启动 [IMServer](https://github.com/suisIneedU/IMServer)，确认其 MySQL 数据库可用，再检查以下两处设置。

| 配置项 | 文件 | 设置方法 |
| --- | --- | --- |
| 服务端 IPv4 地址 | [net/TcpClient.cpp](net/TcpClient.cpp) | 在 `TcpClient::initNet()` 中修改 `inet_addr(...)` 的参数 |
| TCP 端口 | [net/def.h](net/def.h) | 将 `_DEF_TCP_PORT` 设为服务端监听的端口，默认值为 `4321` |

如果客户端和服务端运行在同一台电脑上，可以把地址改为本机回环地址。

```cpp
addrServer.sin_addr.S_un.S_addr = inet_addr("127.0.0.1");
```

地址和端口都写在源码中，修改后需要重新编译客户端。

### 3. 编译并运行

用 Qt Creator 打开 [IMClient.pro](IMClient.pro)，选择与 Qt 版本匹配的 MinGW 桌面构建套件，点击“构建”，再点击“运行”。

也可以在已配置 Qt 和 MinGW 环境变量的命令行中，从项目根目录执行以下命令。

```powershell
New-Item -ItemType Directory -Path build -Force
Set-Location build
qmake ..\IMClient.pro -spec win32-g++ "CONFIG+=release"
mingw32-make -j4 release
.\release\IMClient.exe
```

如果启动时提示“打开网络失败”，请确认服务端已启动、地址和端口正确，并检查防火墙是否允许该 TCP 连接。

## 用两个账号试聊

1. 打开两个客户端，使用不同的 11 位测试手机号和昵称分别注册并登录。
2. 保持双方在线。在第一个客户端中，点击好友列表左下角的方形按钮，选择“添加好友”，输入第二个账号的昵称。
3. 在第二个客户端中接受申请。回到“联系人”页，点击对方头像，输入消息并点击“发送”。
4. 关闭其中一个客户端并确认退出。在另一个客户端中，该好友的头像会变为黑白。此时再发送消息，会话窗口会显示 `Offline`。

> 当前版本通过 TCP 直接发送账号密码和聊天内容，建议仅在可信的测试环境中使用测试账号。服务端不会保存离线消息供用户下次登录时接收。

## 代码结构

| 文件或目录 | 职责 |
| --- | --- |
| [main.cpp](main.cpp) | 创建 Qt 应用和 `CKernel`，启动事件循环 |
| [ckernel.cpp](ckernel.cpp) | 连接界面信号与槽，分发协议消息，按好友 ID 管理联系人和会话窗口 |
| [logindialog.cpp](logindialog.cpp) | 处理注册、登录和输入校验 |
| [friendlist.cpp](friendlist.cpp)、[friendform.cpp](friendform.cpp) | 展示联系人、处理好友菜单和头像点击事件 |
| [chatdialog.cpp](chatdialog.cpp) | 编辑消息、显示会话内容和离线提示 |
| [mediator/](mediator/) | 在业务逻辑和网络层之间转发数据 |
| [net/](net/) | 实现套接字通信，在 [def.h](net/def.h) 中定义消息类型和数据结构 |
| [res.qrc](res.qrc) | 管理头像和界面图片资源 |

## 消息收发流程

点击“发送”后，`ChatDialog` 将输入内容转为 HTML，先在本地显示，再发出 `sig_sendChat` 信号。`CKernel::slot_sendChat()` 把双方的用户 ID 和消息内容封装为 `_STRU_CHAT_RQ`，经 `TcpClientMediator` 交给 `TcpClient`。网络层先发送包体长度，再发送结构体数据。

服务端将消息转发给在线好友。接收端的 `CKernel::slot_dealData()` 根据包头的 `type` 找到处理函数，`dealChatRq()` 再按发送者 ID 找到对应的聊天窗口并显示消息。如果好友离线，服务端会向发送方返回 `_STRU_CHAT_RS`，触发离线提示。
