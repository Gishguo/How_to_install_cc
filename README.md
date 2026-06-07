# 手把手教你安装 Claude Code 并接入 PackyCode 中转站（小白保姆级教程）

> 这是一份写给**完全没有编程基础**的朋友看的教程。
> 只要你会复制、粘贴、按回车，就能一步步把 Claude Code 装好并能正常对话。
>
> 全程在 **Windows 电脑** 上演示（macOS 步骤在文末附录）。
> 遇到任何一步看不懂，就**照着截图/命令原样复制**即可，不要自己改。

---

## 目录

- [0. 这份教程能帮你得到什么](#0-这份教程能帮你得到什么)
- [1. 名词扫盲（30 秒看懂）](#1-名词扫盲30-秒看懂)
- [2. 第一步：安装 Node.js（Claude Code 的运行环境）](#2-第一步安装-nodejsclaude-code-的运行环境)
- [3. 第二步：安装 Claude Code](#3-第二步安装-claude-code)
- [4. 第三步：注册 PackyCode 并创建令牌（API Key）](#4-第三步注册-packycode-并创建令牌api-key)
- [5. 第四步：配置 settings.json 接入 PackyCode](#5-第四步配置-settingsjson-接入-packycode)
- [6. 第五步（可选）：配置代理端口 7897](#6-第五步可选配置代理端口-7897)
- [7. 第六步：启动并测试](#7-第六步启动并测试)
- [8. 进阶：用 CC Switch 一键切换中转站 / 模型（DeepSeek 等）](#8-进阶用-cc-switch-一键切换中转站--模型deepseek-等)
- [9. 常见问题 FAQ](#9-常见问题-faq)
- [10. 安全提醒](#10-安全提醒)
- [附录 A：macOS / Linux 配置](#附录-amacos--linux-配置)

> 📚 想接其它平台？另有专门教程：
> - **[SiliconFlow（硅基流动）接入教程 →](docs/siliconflow.md)**（用 Kimi K2 / GLM / DeepSeek 等国产模型）

---

## 0. 这份教程能帮你得到什么

做完本教程，你将能在自己的电脑终端里输入 `claude`，然后像聊天一样让 AI 帮你写代码、改文件、回答问题。

我们用的是 **PackyCode 中转站**，好处是：

- **国内可以直接用**，大多数情况下不需要科学上网（梯子）。
- 按量付费，充值比例通常是「1 元 = 1 美元额度」，比官方便宜、好充值。
- 配置一次，长期使用。

> ⚠️ 重要：中转站可以看到你发给 AI 的内容，**不要把公司机密、密码、身份证等高度敏感信息发给它**。

---

## 1. 名词扫盲（30 秒看懂）

| 名词 | 一句话解释 |
| --- | --- |
| **Claude Code** | Anthropic 官方出的 AI 编程命令行工具，在「终端」里运行。 |
| **终端 / 命令行** | 一个黑色窗口，你输入命令、按回车，电脑就执行。Windows 上推荐用 **PowerShell** 或 **CMD**。 |
| **Node.js** | 一个运行环境，Claude Code 是基于它运行的，所以要先装它。 |
| **中转站 / 中转 API** | 帮你把请求转发给 Claude 官方的「中间商」，国内能直连、还更便宜。PackyCode 就是其中之一。 |
| **令牌 / API Key** | 一串以 `sk-` 开头的密码，证明「这是你的账号在用」，要保密。 |
| **settings.json** | Claude Code 的配置文件，告诉它「去哪个中转站」「用哪个令牌」。 |
| **CC Switch** | 一个图形界面小工具，让你在多个中转站 / 模型（如 DeepSeek）之间一键切换，不用手动改文件。 |

---

## 2. 第一步：安装 Node.js（Claude Code 的运行环境）

### 2.1 下载安装

1. 打开浏览器，访问 Node.js 官网：**https://nodejs.org/**
2. 点击页面上 **LTS（长期支持版）** 那个绿色大按钮下载（推荐 **20 或更高版本**）。
3. 下载完双击 `.msi` 安装包，**一路点「Next / 下一步」直到完成**（全部用默认设置即可，不用改任何选项）。

### 2.2 验证是否装好

安装完成后，打开终端（按 `Win` 键，输入 `powershell`，回车打开 **PowerShell**），输入下面两行命令，每行按一次回车：

```powershell
node -v
npm -v
```

如果分别显示出版本号（例如 `v20.11.0` 和 `10.2.4`），说明安装成功 ✅。

> ❓ 如果提示「不是内部或外部命令」：把终端窗口关掉重新打开再试；还不行就重启电脑。

---

## 3. 第二步：安装 Claude Code

在刚才的 PowerShell 窗口里，复制下面这行命令，粘贴后回车：

```powershell
npm install -g @anthropic-ai/claude-code
```

> `-g` 表示「全局安装」，装完后在任何文件夹都能用 `claude` 命令。
> 安装需要联网，可能要等 1～3 分钟，出现一堆文字是正常的，耐心等它结束。

### 安装完验证

```powershell
claude --version
```

显示出一个版本号（例如 `2.x.x`）就说明 Claude Code 装好了 ✅。

> 💡 国内下载 npm 包慢的话，可以先换国内镜像再安装：
> ```powershell
> npm config set registry https://registry.npmmirror.com
> ```
> 然后重新执行上面的 `npm install -g @anthropic-ai/claude-code`。

---

## 4. 第三步：注册 PackyCode 并创建令牌（API Key）

1. 打开浏览器，访问 PackyCode 官网并注册账号：**https://www.packycode.com/**
   （如果该地址打不开，留意官网最新域名，或它跳转到的控制台地址。）
2. 注册并登录后，先**充值**一点额度（新用户通常有体验赠送，几块钱就能先测试）。
3. 进入控制台的 **「API 令牌 / Tokens」** 页面，点击 **「添加令牌 / 创建令牌」**。
4. 创建时注意：
   - **名称**：随便填，例如 `ClaudeCode`。
   - **分组**：⚠️ **一定要选 `CC`（Claude Code 专用）分组**。这是为 Claude Code 优化的，最稳定。
   - **额度**：建议设为「无限制」，其它保持默认。
5. 点击提交，会生成一串 **以 `sk-` 开头的令牌**。**立刻复制并保存好**（例如存到记事本），后面要用到。

> 🔴 红线提醒：`CC` 分组**只能给 Claude Code 用**，不要拿去接 Cline、OpenCode 等第三方工具，否则可能触发风控被封号。
>
> 🔎 关于中转站地址（Base URL）：**请以你控制台里实际显示的为准**。
> 常见取值是 `https://api.packycode.com`；部分账号 / 新版可能是 `https://www.packyapi.com`。
> 控制台一般会在「使用文档 / 接入说明」里直接告诉你该填哪个，照抄即可。

---

## 5. 第四步：配置 settings.json 接入 PackyCode

这一步是告诉 Claude Code：「去 PackyCode，用我的令牌」。

### 5.1 打开配置文件夹

按 `Win + R` 键，弹出小窗口，输入下面这行后回车：

```
%userprofile%\.claude
```

会打开一个名为 `.claude` 的文件夹（这就是 Claude Code 的「家目录」）。

> 如果提示文件夹不存在：先在终端里运行一次 `claude`（见第 7 步），它会自动创建这个文件夹，然后再回来这一步。

### 5.2 创建 / 编辑 settings.json

在 `.claude` 文件夹里找 `settings.json` 文件：

- **如果已经有**：用记事本打开它。
- **如果没有**：在空白处右键 → 新建 → 文本文档，把它**重命名为 `settings.json`**（注意：要把后缀 `.txt` 去掉，文件名就是 `settings.json`）。
  - 看不到后缀名？在文件夹顶部「查看」里勾选「文件扩展名」。

### 5.3 粘贴下面的配置

用记事本打开 `settings.json`，把里面内容**全部删掉**，换成下面这段（注意把 `sk-你的令牌` 替换成第 4 步复制的真实令牌）：

```json
{
  "env": {
    "ANTHROPIC_BASE_URL": "https://api.packycode.com",
    "ANTHROPIC_AUTH_TOKEN": "sk-你的令牌",
    "CLAUDE_CODE_ATTRIBUTION_HEADER": "0",
    "CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC": "1",
    "CLAUDE_CODE_DISABLE_TERMINAL_TITLE": "1"
  }
}
```

**逐行说明：**

| 配置项 | 作用 |
| --- | --- |
| `ANTHROPIC_BASE_URL` | 中转站地址。**以控制台显示为准**，常见为 `https://api.packycode.com`。 |
| `ANTHROPIC_AUTH_TOKEN` | 你的 `sk-` 令牌。中转站要用这个变量（不是 `ANTHROPIC_API_KEY`）。 |
| `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC` | 关闭非必要的后台联网请求，更稳。 |
| 其余两项 | 关闭统计上报和终端标题修改，保持干净。 |

> ⚠️ 两个最容易踩的坑：
> 1. **地址结尾不要加 `/v1`**。Claude Code 会自动补全，你多加了反而报错。
> 2. JSON 格式要严格：**英文双引号 `"`**、逗号别漏别多、最后一行没有多余逗号。改完可把内容贴到 https://jsonlint.com 检查格式。

保存文件（记事本：文件 → 保存，或 `Ctrl + S`）。

---

## 6. 第五步（可选）：配置代理端口 7897

**大多数情况下用 PackyCode 国内直连，不需要这一步，可直接跳到第 7 步测试。**

只有当你遇到以下情况才需要配置代理：
- 你的网络环境必须走代理才能联网；
- 或你后面想切换到 **Claude 官方 / 其它需要科学上网的服务**。

你的本地 HTTP 代理端口是 **7897**（常见于 Clash / Clash Verge 等工具）。配置方法二选一：

### 方法 A：写进 settings.json（推荐，跟 Claude Code 绑定）

在 `settings.json` 的 `env` 里加两行（注意前一行末尾要补英文逗号）：

```json
{
  "env": {
    "ANTHROPIC_BASE_URL": "https://api.packycode.com",
    "ANTHROPIC_AUTH_TOKEN": "sk-你的令牌",
    "HTTP_PROXY": "http://127.0.0.1:7897",
    "HTTPS_PROXY": "http://127.0.0.1:7897",
    "CLAUDE_CODE_ATTRIBUTION_HEADER": "0",
    "CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC": "1",
    "CLAUDE_CODE_DISABLE_TERMINAL_TITLE": "1"
  }
}
```

### 方法 B：临时在终端里设置（只对当前窗口有效）

**PowerShell：**
```powershell
$env:HTTPS_PROXY="http://127.0.0.1:7897"
$env:HTTP_PROXY="http://127.0.0.1:7897"
```

**CMD：**
```cmd
set HTTPS_PROXY=http://127.0.0.1:7897
set HTTP_PROXY=http://127.0.0.1:7897
```

> `127.0.0.1` 是「你自己这台电脑」，`7897` 是代理软件监听的端口。
> 如果你的代理软件端口不是 7897（比如 Clash 默认常见 7890），改成对应数字即可。
> **用 PackyCode 直连时，建议不要开代理**，以免反而连不上。

---

## 7. 第六步：启动并测试

1. 打开一个**新的** PowerShell 窗口（让配置生效）。
2. （可选）先进入一个你想让 AI 帮忙的项目文件夹，例如：
   ```powershell
   cd D:\我的项目
   ```
3. 输入命令并回车：
   ```powershell
   claude
   ```
4. 第一次运行可能会问你一些初始化选项（主题、是否信任当前文件夹等），按提示选择即可。
5. 出现对话界面后，随便打一句话测试，比如：

   ```
   你好，请用一句话介绍你自己
   ```

   能收到 AI 的中文回复，就说明 **全部配置成功** 🎉。

> ❌ 如果报错，请直接看下面的 [常见问题 FAQ](#9-常见问题-faq)。

---

## 8. 进阶：用 CC Switch 一键切换中转站 / 模型（DeepSeek 等）

如果你不想每次手动改 `settings.json`，或者想在 **PackyCode、DeepSeek、Claude 官方** 等多个服务间快速切换，可以用社区开源的图形工具 **CC Switch**。

### 8.1 安装 CC Switch

1. 打开它的 GitHub 仓库：**https://github.com/farion1231/cc-switch**
2. 在右侧 **Releases** 里下载对应 Windows 的安装包（一般是 `.exe` 或 `.msi`），下载后安装打开。

### 8.2 添加多个配置（供应商）

CC Switch 的核心就是：你预先填好几套「供应商配置」，然后点一下就能切换，它会自动帮你改 `settings.json`。

**① 添加 PackyCode 配置：**

| 字段 | 填写 |
| --- | --- |
| 名称 | `PackyCode` |
| Base URL | `https://api.packycode.com`（以控制台为准） |
| API Key / Token | 你的 `sk-` 令牌 |

**② 添加 DeepSeek 配置（用便宜的国产模型）：**

DeepSeek 提供了兼容 Anthropic 的接口，可以直接给 Claude Code 用。

| 字段 | 填写 |
| --- | --- |
| 名称 | `DeepSeek` |
| Base URL | `https://api.deepseek.com/anthropic` |
| API Key / Token | 在 https://platform.deepseek.com 创建的 DeepSeek 令牌 |
| 模型 | `deepseek-chat`（如界面里有「模型」一栏就填它） |

> 如果用手动改 `settings.json` 的方式接 DeepSeek，对应配置长这样：
> ```json
> {
>   "env": {
>     "ANTHROPIC_BASE_URL": "https://api.deepseek.com/anthropic",
>     "ANTHROPIC_AUTH_TOKEN": "sk-你的DeepSeek令牌",
>     "ANTHROPIC_MODEL": "deepseek-chat",
>     "ANTHROPIC_SMALL_FAST_MODEL": "deepseek-chat"
>   }
> }
> ```

**③ 添加 Claude 官方配置（可选，需要科学上网）：**

| 字段 | 填写 |
| --- | --- |
| 名称 | `Claude 官方` |
| Base URL | 留空（用官方默认） |
| API Key | 你的官方 API Key |

### 8.3 一键切换

之后想用哪个，就在 CC Switch 里**点一下那个配置 → 应用 / 切换**，它会自动改好 `settings.json`。
**切换后要重启 Claude Code（关掉终端重开再运行 `claude`）才会生效。**

> 这就是你说的「类似 CC Switch 接入不同模型（如 DeepSeek）」的玩法：
> 同一个 Claude Code，背后换成不同的中转站 / 模型，按需切换即可。

---

## 9. 常见问题 FAQ

**Q1：输入 `claude` 提示「不是内部或外部命令 / command not found」？**
- Claude Code 没装好或终端没重开。关掉终端重新打开；确认第 3 步 `claude --version` 能出版本号。

**Q2：连接报错，比如 `Connection error` / `fetch failed` / 一直转圈？**
- 检查 `settings.json` 里的 Base URL 是否和**控制台显示的一致**（试试 `https://api.packycode.com` 与 `https://www.packyapi.com`）。
- 检查令牌有没有复制完整、有没有多空格。
- 确认账户**有余额**。
- 如果你开了代理又连不上：把代理关掉（PackyCode 直连一般不需要代理）。

**Q3：报错 `401` / `Invalid API key` / `unauthorized`？**
- 令牌错了或失效。回控制台确认，重新复制粘贴；确保用的是 **`ANTHROPIC_AUTH_TOKEN`** 这个变量名。

**Q4：报错 `model not found` / 找不到模型？**
- 多半是 Base URL 填错（结尾别加 `/v1`），或令牌分组选错（要选 `CC` 分组）。

**Q5：改了配置没生效？**
- 配置改完一定要**关掉终端、重新打开**再运行 `claude`。

**Q6：JSON 报错 / 启动直接崩？**
- 多半是 `settings.json` 格式错了（引号、逗号问题）。把内容贴到 https://jsonlint.com 检查。

**Q7：怎么退出 Claude Code？**
- 在对话界面输入 `/exit` 回车，或按两次 `Ctrl + C`。

---

## 10. 安全提醒

- 🔐 **令牌（`sk-` 开头）等同于密码**，不要发到群里、不要上传到公开仓库、不要写进会被分享的代码里。
- 🕵️ 中转站能看到你的请求内容，**别传高度敏感数据**（密码、密钥、隐私信息）。
- 💰 注意账户余额和用量，避免欠费导致中断。
- ✅ 选择中转站时优先选**口碑好、运营时间长**的服务商。

---

## 附录 A：macOS / Linux 配置

步骤和 Windows 基本一致，只是路径和命令不同：

1. 装 Node.js（官网下载，或用 `brew install node`），然后：
   ```bash
   npm install -g @anthropic-ai/claude-code
   ```
2. 配置文件在 `~/.claude/settings.json`，内容和第 5 步完全一样。
   ```bash
   mkdir -p ~/.claude
   nano ~/.claude/settings.json   # 粘贴配置后，Ctrl+O 保存，Ctrl+X 退出
   ```
3. 代理（如需要）：
   ```bash
   export HTTPS_PROXY=http://127.0.0.1:7897
   export HTTP_PROXY=http://127.0.0.1:7897
   ```
4. 运行：
   ```bash
   claude
   ```

---

> 📌 本教程中转站地址（Base URL）以 **你 PackyCode 控制台实际显示的为准**；平台域名可能更新，遇到连不上优先核对官网最新地址。
> 祝你玩得开心，Happy Coding! 🚀
