---
name: wechat-automation
description: 微信RPA自动化技能。基于pywechat3（pip install pywechat127）实现Windows PC微信自动化操作，包括发消息、批量群发、读取聊天记录、获取通讯录、自动回复、朋友圈管理等。当用户需要操作微信（发消息、查记录、自动回复等）时激活。
---

# WeChat Automation Skill

## 环境要求

- **操作系统**：Windows 10/11（必须，pywechat3 仅支持 Windows）
- **微信版本**：PC微信 3.9.12.x / 4.0+
- **Python**：3.x
- **依赖**：`pip install pywechat127`

## ⚠️ 沙箱限制说明

pywechat3 基于 `pywinauto` + `pyautogui` 实现 UI 自动化，**必须在用户真实桌面环境中运行**，不能在 OpenClaw 沙箱中直接执行。

因此，所有脚本都通过以下机制工作：
1. 检查环境是否就绪
2. 生成独立的执行脚本到用户桌面
3. 由用户手动双击运行（绕过沙箱）

---

## 一键安装依赖

```powershell
pip install pywechat127 psutil pywin32
```

---

## 快速开始

### 第一步：检查环境

运行检查脚本，确认微信已安装且 Python 环境正常：

```bash
python "C:\Users\HUAWEI\.openclaw\workspace\skills\wechat-automation\scripts\check_env.py"
```

### 第二步：初始化微信

```bash
python "C:\Users\HUAWEI\.openclaw\workspace\skills\wechat-automation\scripts\init_wechat.py"
```

---

## 核心功能

### 1. 发送消息（单发）

```python
from pywechat.WechatAuto import Messages

# 给单个好友发送消息
Messages.send_message_to_friend(
    friend="好友备注或昵称",
    message="消息内容",
    tickle=False,        # 是否拍一拍
    search_pages=5,     # 滚动查找好友次数
    close_wechat=True   # 完成后关闭微信
)
```

### 2. 批量发送消息

```python
from pywechat.WechatAuto import Messages

# 给多个好友发送不同消息
Messages.send_messages_to_friends(
    friends=["好友1", "好友2"],
    messages=[["消息1"], ["消息2"]],
    delay=0.4,
    close_wechat=True
)

# 给单个好友发送多条消息
Messages.send_messages_to_friend(
    friend="好友",
    messages=["消息1", "消息2", "消息3"],
    delay=0.4
)
```

### 3. 发送文件

```python
from pywechat.WechatAuto import Files

# 发送文件给好友
Files.send_file_to_friend(
    friend="好友备注",
    file_path=r"C:\path\to\file.pdf"
)

# 批量发送（文件夹内所有文件）
Files.send_files_to_friends(
    friends=["好友1", "好友2"],
    folder_path=r"C:\path\to\folder"
)
```

### 4. 读取聊天记录

```python
from pywechat.WechatTools import Tools

# 拉取好友聊天记录（200条）
contents, senders, types = Tools.pull_messages(
    friend="好友备注",
    number=200
)
for content, sender, msg_type in zip(contents, senders, types):
    print(f"[{sender}] {content}")
```

### 5. 监听新消息

```python
from pywechat.WechatAuto import Messages

# 检查是否有新消息（返回新消息列表）
new_messages = Messages.check_new_message(
    duration="5min",     # 监听时长
    save_file=True,      # 是否保存新收到的文件
    target_folder=r"E:\WeChatFiles"
)
```

### 6. 获取通讯录

```python
from pywechat.WechatAuto import Contacts

# 获取所有好友信息（昵称/备注/微信号/地区等）
friends_info = Contacts.get_friends_info()

# 获取群聊列表
groups_info = Contacts.get_groups_info()

# 获取企业微信好友
enterprise_friends = Contacts.get_enterprise_friends()
```

### 7. 自动回复

```python
from pywechat.utils import auto_reply_to_friend_decorator

@auto_reply_to_friend_decorator(duration="30min", friend="好友备注")
def reply_func(newMessage):
    if "在吗" in newMessage:
        return "你好，我暂时不在，有事请留言"
    return "收到，谢谢"

reply_func()
```

### 8. 朋友圈操作

```python
from pywechat.WechatAuto import Moments

# 发朋友圈（文字+图片）
Moments.post_moment(
    content="今天是个好日子！",
    images=[r"C:\pic1.jpg", r"C:\pic2.jpg"]
)

# 爬取朋友圈数据
all_moments = Moments.get_moments(limit=50)
```

### 9. 好友/群聊管理

```python
from pywechat.WechatAuto import FriendSettings, GroupSettings

# 修改好友备注
FriendSettings.change_friend_remark(
    friend="好友备注",
    new_remark="新备注"
)

# 修改群聊名称
GroupSettings.change_group_name(
    group="群聊名称",
    new_name="新群名"
)

# 同意好友请求
FriendSettings.accept_friend_request(user_id="friend_user_id")
```

---

## 高级功能

### 读取微信本地缓存文件

微信的图片/视频以 `.dat` 加密文件存储在本地，可解密：

```python
from pywechat.utils import decrypt_image_dat, dat_to_video

# 解密微信图片
decrypt_image_dat(
    dat_file=r"C:\Users\XXX\WeChat Files\XXX\FileStorage\Image\2026-04\xxx.dat",
    output_folder=r"E:\WeChatDecrypted",
    filename="photo1"
)

# 解密微信视频
dat_to_video(
    dat_file=r"C:\path\to\video.dat",
    output_folder=r"E:\Videos",
    filename="video1",
    transcode=True  # 自动转H.264
)
```

---

## 错误排查

| 错误信息 | 原因 | 解决方法 |
|----------|------|----------|
| `WeChatNotStartError` | 微信未启动 | 先手动启动微信，或确保已添加到环境变量 |
| `ElementNotFoundError` | 微信 UI 元素未找到 | 微信版本可能不兼容，或 UI 元素有变化 |
| `NotInstalledError` | 未找到微信注册表 | 确认微信 3.9+ 已正确安装 |
| `NoSuchFriendError` | 好友备注错误 | 检查好友备注名是否精确匹配 |
| `TimeoutError` | 操作超时 | 增加 `search_pages` 或检查网络 |

### 中文消息发送乱码

pywechat 默认使用剪贴板方式发送（`copy + Ctrl+V`），无需担心编码问题。如果出现乱码，确认系统默认输入法为中文。

---

## 微信路径配置

pywechat 会自动从注册表和环境变量查找微信路径。如需手动指定：

```python
from pywechat.WechatTools import Tools

# 添加微信到环境变量（只需执行一次）
Tools.set_wechat_as_environ_path()

# 或手动传入路径
Messages.send_message_to_friend(
    friend="好友",
    message="测试",
    wechat_path=r"C:\Program Files\Tencent\WeChat\WeChat.exe"
)
```

---

## 技术架构

- **UI 自动化**：`pywinauto`（Windows 原生 UI 自动化 API）
- **输入模拟**：`pyautogui`（剪贴板 + 键盘模拟）
- **发消息原理**：复制到剪贴板 → `Ctrl+V` 粘贴 → `Alt+S` 发送
- **文件加密**：`pypiwin32`（Windows API 调用）
- **多线程**：支持多任务轮流执行（`ThreadPoolExecutor`）

---

## 参考文档

- pywechat GitHub（Hello-Mr-Crab）：https://github.com/Hello-Mr-Crab/pywechat
- PyPI：https://pypi.org/project/pywechat127/
- UI 元素定义：./references/uielements_notes.md
- 常见问题：./references/faq.md
