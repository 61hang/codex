# OpenClaw 完整卸载指南（人话保姆版）

> 给谁写的：跟风装过 OpenClaw（小龙虾）、现在想彻底卸干净的人  
> 写作目标：你不用懂技术，也能按步骤操作，不慌不乱  
> 校验日期：2026-03-12

先说一句大实话：
“卸载”不是落后，也不是反技术。它只是把你机器上的控制权拿回来。

这份文档不会跟你讲大道理，只做一件事：**把 OpenClaw 从本机和账号里清干净**。

![OpenClaw 卸载流程图](./assets/openclaw-uninstall-flow.svg)

---

## 0. 开始前，先把这 3 件事想清楚

1. 你想不想保留聊天记录和配置？  
想保留就先备份，不想保留就直接删。
2. 你用的是哪种安装方式？  
常见是 `npm`、`brew`、`openclaw app`。
3. 你用过 API Key 吗？  
用过就必须吊销，不然可能继续扣费。

---

## 1. 先备份（可选，但我建议你做）

如果你有一点点可能“以后要回看设置”，先执行：

```bash
openclaw backup create
```

如果命令报错“找不到 openclaw”，也没关系，继续往下做卸载。

---

## 1.5 系统分流（转发给朋友就看这里）

你可以让朋友只看自己系统这一段，不用在全文里筛命令。

### A 线：macOS 用户（照着做）

```bash
# 1) 停服务
openclaw gateway stop

# 2) 官方卸载
openclaw uninstall

# 3) 删程序入口（按你安装方式执行；提示未安装可忽略）
npm rm -g openclaw
pnpm remove -g openclaw
bun remove -g openclaw
brew uninstall openclaw-cli
brew uninstall --cask openclaw
brew uninstall --cask --zap openclaw

# 4) 删状态目录
echo "${OPENCLAW_STATE_DIR:-$HOME/.openclaw}"
rm -rf "${OPENCLAW_STATE_DIR:-$HOME/.openclaw}"
rm -rf ~/.openclaw-*
rm -rf ~/.openclaw/workspace

# 5) 如果服务还在，手工清 launchd
launchctl bootout gui/$UID/ai.openclaw.gateway 2>/dev/null || true
rm -f ~/Library/LaunchAgents/ai.openclaw.gateway.plist
rm -f ~/Library/LaunchAgents/ai.openclaw.*.plist ~/Library/LaunchAgents/com.openclaw.*.plist 2>/dev/null || true

# 6) 验收
command -v openclaw || echo "CLI 已移除"
launchctl list | rg -i openclaw || echo "无 launchd 残留"
ls -la ~ | rg '\.openclaw' || echo "无 .openclaw 目录残留"
```

### B 线：Windows 用户（照着做）

在 PowerShell 执行：

```powershell
# 1) 停服务
openclaw gateway stop

# 2) 官方卸载
openclaw uninstall

# 3) 删程序入口（按你安装方式执行；提示未安装可忽略）
npm rm -g openclaw
pnpm remove -g openclaw
bun remove -g openclaw

# 4) 删状态目录
Remove-Item -Recurse -Force "$env:USERPROFILE\.openclaw" -ErrorAction SilentlyContinue
Get-ChildItem "$env:USERPROFILE" -Filter ".openclaw-*" -Directory -ErrorAction SilentlyContinue | Remove-Item -Recurse -Force

# 5) 如果任务还在，手工删除
schtasks /Delete /F /TN "OpenClaw Gateway"
Remove-Item -Force "$env:USERPROFILE\.openclaw\gateway.cmd" -ErrorAction SilentlyContinue

# 6) 验收
where openclaw
schtasks /Query /FO LIST | findstr /I OpenClaw
dir $env:USERPROFILE | findstr /I ".openclaw"
```

如果你想看每一步为什么这样做，再从第 2 节往下看详细解释。

---

## 2. 第一步不是删除，而是先停掉它

很多人一上来 `rm -rf`，然后报“文件被占用”。原因是它还在后台跑。

### 2.1 如果你是后台服务模式

macOS / Linux / Windows 都先试：

```bash
openclaw gateway stop
```

### 2.2 如果你是前台运行（终端里正在刷日志）

直接按：

`Ctrl + C`

### 2.3 你怎么判断“停掉了”？

可以执行：

```bash
openclaw gateway status
```

如果你看不到运行中的 gateway，说明这步完成。

---

## 3. 用官方卸载器先做一遍（最省心）

先执行：

```bash
openclaw uninstall
```

如果你是脚本/自动化环境，用：

```bash
openclaw uninstall --all --yes --non-interactive
```

这一步比“只卸 npm 包”更完整，因为它会处理服务相关内容。

---

## 4. 按你当初的安装方式，删掉程序入口

这里只做你“真的安装过”的那一项，不要全跑一遍。

### 4.1 npm 安装

```bash
npm rm -g openclaw
```

### 4.2 pnpm 安装

```bash
pnpm remove -g openclaw
```

### 4.3 bun 安装

```bash
bun remove -g openclaw
```

### 4.4 Homebrew CLI 安装（公式包）

```bash
brew uninstall openclaw-cli
```

### 4.5 Homebrew App 安装（图形版）

```bash
brew uninstall --cask openclaw
```

如果你希望把 cask 记住的垃圾文件也一并清：

```bash
brew uninstall --cask --zap openclaw
```

---

## 5. 真正“拔草除根”的关键：删状态目录

很多教程到这里就结束了，但其实最关键的是这一步。

![OpenClaw 残留清理地图](./assets/openclaw-residue-map.svg)

### 5.1 macOS / Linux

先看清楚它准备用哪个目录：

```bash
echo "${OPENCLAW_STATE_DIR:-$HOME/.openclaw}"
```

确认无误后再删：

```bash
rm -rf "${OPENCLAW_STATE_DIR:-$HOME/.openclaw}"
rm -rf ~/.openclaw-*
rm -rf ~/.openclaw/workspace
```

注意：`rm -rf` 很危险。别手改路径，复制粘贴执行。

### 5.2 Windows（PowerShell）

```powershell
Remove-Item -Recurse -Force "$env:USERPROFILE\.openclaw" -ErrorAction SilentlyContinue
Get-ChildItem "$env:USERPROFILE" -Filter ".openclaw-*" -Directory -ErrorAction SilentlyContinue | Remove-Item -Recurse -Force
```

---

## 6. 如果 `openclaw` 命令已经坏了，用“手工兜底方案”

这一步只在你遇到“命令不存在但服务还在跑”时使用。

### 6.1 macOS（launchd）

```bash
launchctl bootout gui/$UID/ai.openclaw.gateway 2>/dev/null || true
rm -f ~/Library/LaunchAgents/ai.openclaw.gateway.plist
rm -f ~/Library/LaunchAgents/ai.openclaw.*.plist ~/Library/LaunchAgents/com.openclaw.*.plist 2>/dev/null || true
```

### 6.2 Linux（systemd --user）

```bash
systemctl --user disable --now openclaw-gateway.service
rm -f ~/.config/systemd/user/openclaw-gateway.service
systemctl --user daemon-reload
```

### 6.3 Windows（计划任务）

```powershell
schtasks /Delete /F /TN "OpenClaw Gateway"
Remove-Item -Force "$env:USERPROFILE\.openclaw\gateway.cmd" -ErrorAction SilentlyContinue
```

---

## 7. 这一步容易被忽略：清理 PATH 残留

有些安装脚本会悄悄往你的 shell 配置里加 PATH 行。

先查：

```bash
rg -n 'openclaw|\.local/bin|\.npm-global' ~/.zshrc ~/.bashrc ~/.profile 2>/dev/null
```

看到不再需要的 `export PATH=...`，手动删掉对应行。

你可以重点看这两种：
- `export PATH="$HOME/.local/bin:$PATH"`
- `export PATH="$HOME/.npm-global/bin:$PATH"`

---

## 8. 卸载后最重要的一步：吊销 API Key

![API Key 吊销清单图](./assets/openclaw-api-key-revoke.svg)

只删本地程序，不吊销密钥，扣费风险依然在。

常见入口：
- OpenAI: <https://platform.openai.com/api-keys>
- Anthropic: <https://console.anthropic.com/settings/keys>
- DeepSeek: <https://platform.deepseek.com/api_keys>

建议动作：
1. 找到给 OpenClaw 用过的 key。
2. 点 `Delete` / `Revoke`。
3. 去计费页确认后续没有新调用。

---

## 9. 最后 1 分钟：做“干净卸载验收”

### 9.1 macOS / Linux

```bash
command -v openclaw || echo "CLI 已移除"
launchctl list | rg -i openclaw || echo "无 launchd 残留（macOS）"
systemctl --user list-unit-files | rg -i openclaw || echo "无 systemd 残留（Linux）"
ls -la ~ | rg '\.openclaw' || echo "无 .openclaw 目录残留"
```

### 9.2 Windows

```powershell
where openclaw
schtasks /Query /FO LIST | findstr /I OpenClaw
dir $env:USERPROFILE | findstr /I ".openclaw"
```

你达到下面 4 条，就可以宣布“彻底卸载完成”：
- `openclaw` 命令不可用（或你明确保留它）。
- 没有 OpenClaw 相关自启动服务/任务。
- `~/.openclaw` 和 `~/.openclaw-*` 都不存在。
- API Key 已吊销。

---

## 常见问题（你大概率会遇到）

### Q1：我执行了卸载，但还是能运行 `openclaw`

大概率是 PATH 里还有另一个安装入口（npm / brew / `~/.local/bin`）。
回到第 4 步和第 7 步再核查一次。

### Q2：删目录时报权限错误

先确认当前用户是否是安装时用户。  
必要时在你清楚后果的前提下使用管理员权限再执行。

### Q3：我怕误删文件

先把每条 `rm -rf` 前的路径 `echo` 出来确认。  
不确定就停下来，不要硬删。

### Q4：我在远程机器跑 gateway，本机删了还会继续工作吗

会。因为远程模式下状态目录在 gateway 那台主机。  
你需要在 gateway 主机上重复执行“停服务 + 卸载 + 删目录”。

---

## 一句话总结

卸载 OpenClaw 的正确姿势不是“删一个命令”，而是这 5 件事：

1. 停服务  
2. 卸程序  
3. 删状态目录  
4. 清系统残留  
5. 吊销 API Key

做到这五条，才算真的干净。

---

## 参考来源（官方）

- OpenClaw 卸载文档：  
  <https://raw.githubusercontent.com/openclaw/openclaw/main/docs/install/uninstall.md>
- OpenClaw CLI 卸载命令：  
  <https://raw.githubusercontent.com/openclaw/openclaw/main/docs/cli/uninstall.md>
- OpenClaw FAQ（数据目录/启停）：  
  <https://raw.githubusercontent.com/openclaw/openclaw/main/docs/help/faq.md>
- OpenClaw 安装器说明：  
  <https://raw.githubusercontent.com/openclaw/openclaw/main/docs/install/installer.md>
- OpenClaw 安装脚本：  
  <https://raw.githubusercontent.com/openclaw/openclaw/main/scripts/install.sh>
- Homebrew Formula（openclaw-cli）：  
  <https://formulae.brew.sh/formula/openclaw-cli>
- Homebrew Cask（openclaw）：  
  <https://formulae.brew.sh/cask/openclaw>
- npm registry（openclaw）：  
  <https://registry.npmjs.org/openclaw/latest>
- OpenAI API Keys：  
  <https://platform.openai.com/api-keys>
- Anthropic API Keys：  
  <https://console.anthropic.com/settings/keys>
- DeepSeek API Keys：  
  <https://platform.deepseek.com/api_keys>
