# OpenClaw 安装与微信接入指南

> 本技能记录在 macOS 上安装 OpenClaw 并接入微信的完整流程

---

## 一、环境要求

- macOS 12.0 或更高版本
- Node.js 18+ (推荐使用 nvm 管理)
- Homebrew
- 微信 Mac 客户端

---

## 二、安装步骤

### 2.1 安装 Node.js

```bash
# 安装 nvm
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.0/install.sh | bash

# 安装 Node.js
nvm install 24
nvm use 24
nvm alias default 24
```

### 2.2 安装 OpenClaw

```bash
# 全局安装
npm install -g openclaw

# 验证安装
openclaw --version
```

### 2.3 初始化工作空间

```bash
# 创建工作空间
mkdir -p ~/.openclaw/workspace
cd ~/.openclaw/workspace

# 初始化基本文件
touch MEMORY.md USER.md SOUL.md TOOLS.md HEARTBEAT.md
mkdir -p memory scripts config
```

### 2.4 启动 Gateway

```bash
# 启动 Gateway 服务
openclaw gateway start

# 检查状态
openclaw gateway status
```

---

## 三、微信接入配置

### 3.1 安装微信扩展

```bash
# 微信扩展通常通过 OpenClaw 配置
# 检查扩展目录
ls ~/.openclaw/extensions/

# 如果没有微信扩展，需要配置
```

### 3.2 配置微信通道

编辑 `~/.openclaw/openclaw.json`：

```json
{
  "plugins": {
    "entries": {
      "openclaw-weixin": {
        "enabled": true,
        "config": {
          "autoStart": true
        }
      }
    }
  },
  "agents": {
    "defaults": {
      "model": "modelstudio/glm-5"
    }
  }
}
```

### 3.3 重启 Gateway

```bash
openclaw gateway restart
```

### 3.4 扫码登录

1. 打开微信 Mac 客户端
2. Gateway 启动后会生成二维码
3. 用手机微信扫码授权
4. 授权后即可通过微信与 AI 对话

---

## 四、代理配置（重要！）

### 4.1 配置系统代理

```bash
# 编辑 ~/.zshrc
echo 'export http_proxy=http://127.0.0.1:7897' >> ~/.zshrc
echo 'export https_proxy=http://127.0.0.1:7897' >> ~/.zshrc
echo 'export all_proxy=socks5://127.0.0.1:7897' >> ~/.zshrc

# 生效
source ~/.zshrc
```

### 4.2 Clash 端口确认

```bash
# 检查 Clash 代理端口
netstat -an | grep LISTEN | grep 7897

# 或查看 Clash 配置
cat ~/Library/Application\ Support/*/clash-verge*/config.yaml | grep port
```

---

## 五、常用功能配置

### 5.1 数据同步

```bash
# 创建同步脚本
cat > ~/.openclaw/workspace/scripts/sync.sh << 'EOF'
#!/bin/bash
# 同步到云端服务器
rsync -avz ~/.openclaw/workspace/memory/ user@server:/path/to/backup/
EOF

chmod +x ~/.openclaw/workspace/scripts/sync.sh
```

### 5.2 心跳任务

编辑 `HEARTBEAT.md`：

```markdown
# HEARTBEAT.md

## 每日任务
- 检查是否有待办事项
- 数据同步到云端

## 数据同步
命令：~/.openclaw/workspace/scripts/sync.sh push
```

### 5.3 科研推送（可选）

```bash
# 安装所需工具
npm install -g playwright
pip3 install arxiv

# 创建推送脚本
# 见 scripts/arxiv_search.py
```

---

## 六、微信操作技巧

### 6.1 发送文字消息

```bash
# 使用 AppleScript
osascript -e 'tell application "WeChat" to activate'
osascript -e 'tell application "System Events" to keystroke "消息内容"'
osascript -e 'tell application "System Events" to keystroke return'
```

### 6.2 发送图片

```bash
# 先设置剪贴板，再粘贴
osascript <<EOF
tell application "System Events"
    set theFile to POSIX file "/path/to/image.png" as alias
    set the clipboard to theFile
end tell
EOF

osascript -e 'tell application "System Events" to keystroke "v" using command down'
osascript -e 'tell application "System Events" to keystroke return'
```

### 6.3 搜索联系人（用拼音）

```bash
# 微信中文搜索不稳定，用英文拼音更可靠
osascript -e 'tell application "System Events" to keystroke "f" using command down'
osascript -e 'tell application "System Events" to keystroke "hulanhuohuo"'  # 呼兰火火
osascript -e 'tell application "System Events" to keystroke return'
```

### 6.4 注意事项

- ❌ 微信不支持通过剪贴板发送音频文件（mp3）
- ✅ 可以发送图片（png/jpg）
- ✅ 中文搜索可能失败，建议用拼音

---

## 七、常见问题

### Q1: Gateway 启动失败

```bash
# 检查端口占用
lsof -i :3000

# 查看日志
openclaw gateway logs
```

### Q2: 微信消息发不出去

1. 确认微信已激活：`osascript -e 'tell application "WeChat" to activate'`
2. 等待足够时间让微信响应
3. 用英文拼音搜索联系人

### Q3: 代理不生效

1. 确认 Clash 正在运行
2. 确认端口号正确（不是 7890，可能是 7897）
3. 重启 Terminal 或重新打开 shell

### Q4: 图片发送变成文字

- 微信需要用 Finder 设置剪贴板，不是 System Events
- 使用 `peekaboo clipboard` 工具更可靠

---

## 八、推荐工具

### 8.1 浏览器自动化

```bash
# Playwright（推荐）
npm install -g playwright
npx playwright install chromium

# 或使用 Chrome CDP
/Applications/Google\ Chrome.app/Contents/MacOS/Google\ Chrome --remote-debugging-port=9222
```

### 8.2 语音生成

```bash
# ElevenLabs CLI
npm install -g sag

# 配置 API Key
export ELEVENLABS_API_KEY="your-api-key"

# 使用
sag speak "你好" -v "River"
```

### 8.3 其他工具

```bash
# 剪贴板工具
brew install pngpaste  # 或使用 peekaboo

# Apple Notes CLI
pip3 install memo-cli
```

---

## 九、文件结构

```
~/.openclaw/
├── openclaw.json          # 主配置文件
├── workspace/
│   ├── MEMORY.md          # 长期记忆
│   ├── USER.md            # 用户信息
│   ├── SOUL.md            # AI 人格
│   ├── TOOLS.md           # 工具笔记
│   ├── HEARTBEAT.md       # 心跳任务
│   ├── memory/            # 每日记录
│   │   └── YYYY-MM-DD.md
│   ├── scripts/           # 脚本
│   │   ├── sync.sh
│   │   └── wechat_send.sh
│   └── config/            # 配置
│       └── elevenlabs.md
└── extensions/
    └── openclaw-weixin/   # 微信扩展
```

---

## 十、快速检查清单

安装完成后，确认以下项目：

- [ ] `openclaw --version` 能输出版本号
- [ ] `openclaw gateway status` 显示运行中
- [ ] 微信已扫码授权
- [ ] 发送测试消息到微信成功
- [ ] 代理配置正确（`echo $http_proxy`）
- [ ] 数据同步脚本可运行

---

## 十一、参考链接

- OpenClaw 文档：https://docs.openclaw.ai
- GitHub：https://github.com/openclaw/openclaw
- 社区：https://discord.com/invite/clawd

---

*本技能由实际安装经验总结*
*最后更新：2026-03-29*