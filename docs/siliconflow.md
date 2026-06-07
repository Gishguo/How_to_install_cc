# 手把手教你用 Claude Code 接入 SiliconFlow（硅基流动）（小白保姆级）

> 这份教程是 [主教程](../README.md) 的「换中转/换模型」版本。
> 如果你还没装好 Node.js 和 Claude Code，请**先看主教程的第 2、3 步**，装好后再回来。
>
> SiliconFlow（硅基流动）是国产 AI 模型平台，提供 **Kimi K2、GLM、DeepSeek、Qwen** 等几十个模型，
> 它的接口**兼容 Anthropic 格式**，所以可以直接喂给 Claude Code 用，国内直连、不用梯子。

---

## 目录

- [1. 它和 PackyCode 有什么区别](#1-它和-packycode-有什么区别)
- [2. 第一步：注册并实名，拿到 API Key](#2-第一步注册并实名拿到-api-key)
- [3. 第二步：选一个模型](#3-第二步选一个模型)
- [4. 第三步：配置 settings.json](#4-第三步配置-settingsjson)
- [5. 第四步：启动测试](#5-第四步启动测试)
- [6. 想换模型怎么办](#6-想换模型怎么办)
- [7. （可选）官方一键安装脚本](#7-可选官方一键安装脚本)
- [8. 用 CC Switch 在 PackyCode / 硅基流动间一键切换](#8-用-cc-switch-在-packycode--硅基流动间一键切换)
- [9. 常见问题 FAQ](#9-常见问题-faq)

---

## 1. 它和 PackyCode 有什么区别

| | PackyCode 中转站 | SiliconFlow 硅基流动 |
| --- | --- | --- |
| 本质 | 转发到 **Claude 官方模型** 的中转站 | **国产模型平台**（Kimi、GLM、DeepSeek 等） |
| 你用到的「大脑」 | Claude（Sonnet / Opus 等） | 你选的国产模型 |
| 适合 | 想要原汁原味 Claude 体验 | 想用更便宜的国产模型、或体验不同模型 |
| 是否需要梯子 | 否（国内直连） | 否（国内直连） |
| 是否要实名 | 看平台 | **需要实名认证**（上传身份证）才能调用 API |

> 简单说：**配置方式几乎一样**，只是把 `ANTHROPIC_BASE_URL` 换成硅基流动的地址、再指定一个 `ANTHROPIC_MODEL` 模型而已。

---

## 2. 第一步：注册并实名，拿到 API Key

1. 打开浏览器，访问硅基流动官网注册登录：**https://cloud.siliconflow.cn/**
   （支持手机号 / 邮箱 / GitHub 登录。）
2. 登录后进入控制台，完成 **实名认证**（需上传身份证）。
   > ⚠️ 不实名无法调用 API，这一步**必须做**。
3. 在左侧菜单找到 **「API 密钥 / API Keys」** → 点 **「新建 API 密钥」**。
4. 生成一串 **以 `sk-` 开头** 的密钥，**只显示一次，立刻复制保存好**（存到记事本）。

> 💡 新用户一般有一些免费额度可以先测试。

---

## 3. 第二步：选一个模型

硅基流动有几十个模型，**模型名称要写全（带前缀）**。在模型广场查看可用列表和准确名称：
**https://cloud.siliconflow.cn/models**

下面是几个适合写代码 / 给 Claude Code 用的热门模型（**以模型广场实际名称为准**，平台会更新）：

| 推荐用途 | 模型名（填到 `ANTHROPIC_MODEL`） |
| --- | --- |
| 综合 / Agent 编程（推荐首选） | `moonshotai/Kimi-K2-Instruct-0905` |
| 智谱 GLM 系列 | `zai-org/GLM-4.6` |
| DeepSeek 系列 | `deepseek-ai/DeepSeek-V3` |
| 通义千问 Qwen 系列 | `Qwen/Qwen2.5-72B-Instruct` |

> 部分高性能版本前面会带 `Pro/`（如 `Pro/...`），那是付费加速版，**按广场上写的全名复制**即可。

---

## 4. 第三步：配置 settings.json

> 配置文件位置：Windows 在 `C:\Users\你的用户名\.claude\settings.json`。
> 不知道怎么打开？按 `Win + R`，输入 `%userprofile%\.claude` 回车即可。详见 [主教程第 5 步](../README.md#5-第四步配置-settingsjson-接入-packycode)。

用记事本打开 `settings.json`，把内容**全部替换**成下面这段（替换两处：令牌、模型名）：

```json
{
  "env": {
    "ANTHROPIC_BASE_URL": "https://api.siliconflow.cn",
    "ANTHROPIC_AUTH_TOKEN": "sk-你的硅基流动API密钥",
    "ANTHROPIC_MODEL": "moonshotai/Kimi-K2-Instruct-0905",
    "ANTHROPIC_SMALL_FAST_MODEL": "moonshotai/Kimi-K2-Instruct-0905",
    "CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC": "1"
  }
}
```

**逐行说明：**

| 配置项 | 作用 |
| --- | --- |
| `ANTHROPIC_BASE_URL` | 硅基流动地址。**国内用 `.cn`**：`https://api.siliconflow.cn`；海外可用 `.com`。 |
| `ANTHROPIC_AUTH_TOKEN` | 你的 `sk-` 密钥。硅基流动用 Bearer 鉴权，**优先用这个变量名**。 |
| `ANTHROPIC_MODEL` | 主模型，处理主要对话/写代码。 |
| `ANTHROPIC_SMALL_FAST_MODEL` | 处理小任务的快模型，填同一个即可（也可换更小更便宜的）。 |

> ⚠️ 三个最容易踩的坑：
> 1. **变量名优先用 `ANTHROPIC_AUTH_TOKEN`**。如果鉴权失败（401）再试 `ANTHROPIC_API_KEY`。
> 2. **模型名必须写全**（带 `moonshotai/`、`zai-org/` 这种前缀），少一截就「找不到模型」。
> 3. 地址结尾**别画蛇添足加 `/v1`**；JSON 用英文双引号、注意逗号。可用 https://jsonlint.com 检查格式。

保存文件（`Ctrl + S`）。

> 也可以直接复制仓库里的模板：[`examples/settings.siliconflow.json`](../examples/settings.siliconflow.json)，改完令牌即可。

---

## 5. 第四步：启动测试

1. **关掉旧终端，打开一个新的 PowerShell**（让配置生效）。
2. 输入：
   ```powershell
   claude
   ```
3. 出现对话界面后，发一句话测试，比如「你好，请用一句话介绍你自己」。
   能正常中文回复，就接入成功 🎉。

> 顺便确认下：Claude Code 右下角/状态里显示的模型，应该是你设置的国产模型，而不是 Claude。

---

## 6. 想换模型怎么办

Claude Code 一次只能用一个自定义模型。换模型只需**改 `settings.json` 里的 `ANTHROPIC_MODEL`**（和 `ANTHROPIC_SMALL_FAST_MODEL`）那一行，保存后**重启终端再运行 `claude`**即可。

例如想从 Kimi 换成 GLM：

```json
"ANTHROPIC_MODEL": "zai-org/GLM-4.6",
"ANTHROPIC_SMALL_FAST_MODEL": "zai-org/GLM-4.6",
```

> 嫌每次手动改麻烦？看第 8 节用 CC Switch 一键切换。

---

## 7. （可选）官方一键安装脚本

硅基流动提供了自动配置脚本，会帮你设好环境变量并让你用方向键选模型。
**适合 macOS / Linux，或装了 Git Bash 的 Windows**，在终端运行：

```bash
bash -c "$(curl -fsSL https://static01.siliconflow.cn/cdn/assets/claude_code_with_siliconcloud_install_0716.sh)"
```

按提示粘贴你的 API Key、选择模型即可。

> ⚠️ 脚本地址会随官方更新变化，**以硅基流动官方文档为准**：
> https://docs.siliconflow.cn/cn/usercases/use-siliconcloud-in-ClaudeCode

---

## 8. 用 CC Switch 在 PackyCode / 硅基流动间一键切换

如果你既装了 PackyCode 又想随时切到硅基流动，用 [CC Switch](https://github.com/farion1231/cc-switch) 最方便（安装见 [主教程第 8 节](../README.md#8-进阶用-cc-switch-一键切换中转站--模型deepseek-等)）。

在 CC Switch 里新增一个「硅基流动」配置：

| 字段 | 填写 |
| --- | --- |
| 名称 | `SiliconFlow` |
| Base URL | `https://api.siliconflow.cn` |
| API Key / Token | 你的硅基流动 `sk-` 密钥 |
| 模型 | `moonshotai/Kimi-K2-Instruct-0905`（或你想要的模型） |

之后在 PackyCode、SiliconFlow、DeepSeek 之间**点一下就切换**，切换后记得**重启 Claude Code** 生效。

---

## 9. 常见问题 FAQ

**Q1：报错 401 / unauthorized / 鉴权失败？**
- 密钥复制错或没实名。先确认控制台已**实名认证**、账户有额度；
- 把变量名从 `ANTHROPIC_AUTH_TOKEN` 换成 `ANTHROPIC_API_KEY` 再试（或反过来）。

**Q2：报错 `model not found` / 找不到模型？**
- 模型名没写全。回 https://cloud.siliconflow.cn/models **复制完整名称**（含前缀），注意大小写。

**Q3：404 / 连接异常？**
- 国内务必用 `.cn` 域名 `https://api.siliconflow.cn`；地址结尾别加 `/v1`。

**Q4：能正常聊天但写代码/调用工具表现一般？**
- 换更强的模型试试（如 Kimi-K2、GLM-4.6）。不同模型对「Agent 工具调用」能力差别较大。

**Q5：改了配置没反应？**
- 配置改完要**关掉终端重新打开**再运行 `claude`。

---

> 📌 地址、模型名、脚本链接均**以硅基流动官方文档/控制台最新显示为准**。
> 官方文档：https://docs.siliconflow.cn/cn/usercases/use-siliconcloud-in-ClaudeCode
