# WeChat Automation Skill for OpenClaw

基于 [pywechat127](https://pypi.org/project/pywechat127/) 的 OpenClaw 微信自动化技能，支持 Windows PC 微信的完整自动化操作。

## 功能列表

- ✅ 发送文本消息（单人/批量）
- ✅ 发送文件（单人/批量）
- ✅ 读取聊天记录
- ✅ 获取通讯录（好友/群聊/企业微信）
- ✅ 批量群发
- ✅ 朋友圈发图/爬取
- ✅ 自动回复（装饰器写法）
- ✅ 好友/群聊管理
- ✅ .dat 文件解密（图片/视频）

## 环境要求

| 要求 | 版本 |
|------|------|
| 操作系统 | Windows 10 / Windows 11 |
| Python | 3.x |
| 微信版本 | 3.9.12.x / 4.0+ |

## 快速安装

```bash
pip install pywechat127 psutil pywin32
```

## OpenClaw 中使用

在 OpenClaw 中激活此 Skill 后，直接用自然语言描述需求即可，例如：

- "给文件传输助手发一条消息：测试"
- "读取张三的最近200条聊天记录"
- "查看我的所有群聊"
- "给标签为VIP的客户批量发送早安问候"

## 本地独立运行

```bash
# 检查环境
python scripts/check_env.py

# 发送消息
python scripts/send_message.py "好友备注" "消息内容"

# 获取通讯录
python scripts/get_contacts.py friends
python scripts/get_contacts.py groups

# 批量发送（需配置 JSON）
python scripts/batch_send.py --config tasks.json
```

## 沙箱说明

OpenClaw 运行在沙箱环境中，无法直接操作真实 Windows 桌面。使用本 Skill 时：

1. Skill 会自动生成 `.bat` 执行脚本到桌面
2. 用户双击脚本，在真实环境中执行微信自动化
3. 执行结果通过命令行输出回传

## 技术栈

- **UI 自动化**：[pywinauto](https://github.com/pywinauto/pywinauto)
- **输入模拟**：pyautogui（剪贴板 + 键盘）
- **消息发送**：复制→粘贴（Ctrl+V）→发送（Alt+S）
- **Python 版本**：3.x

## 项目结构

```
wechat-automation/
├── SKILL.md                      # OpenClaw Skill 定义
├── README.md                     # 本文件
├── scripts/
│   ├── check_env.py              # 环境检查
│   ├── send_message.py           # 发送消息
│   ├── get_messages.py           # 获取聊天记录
│   ├── get_contacts.py           # 获取通讯录
│   ├── batch_send.py             # 批量发送
│   └── generate_bat.py           # 生成执行脚本（沙箱处理）
└── references/
    └── faq.md                    # 常见问题
```

## 参考资料

- pywechat PyPI：https://pypi.org/project/pywechat127/
- pywechat GitHub：https://github.com/Hello-Mr-Crab/pywechat
- pywinauto 文档：https://pywinauto.readthedocs.io/

## 合规声明

本工具仅供个人学习和研究使用。请勿用于任何商业推广、垃圾信息发送或其他违反微信服务条款的行为。使用本工具的风险由用户自行承担。
