# wl-wordlens

`wl-wordlens` 是一个面向 Wayland 桌面的截图识图翻译工具。运行后使用
`slurp` 选择屏幕区域，程序通过 `grim` 截图并将图片发送到支持视觉输入的
OpenAI-compatible Chat Completions API，随后在 GTK4 窗口中流式显示结果。

## 功能

- 使用 `slurp` 和 `grim` 截取 Wayland 屏幕区域
- 支持 OpenAI-compatible `/chat/completions` 接口
- 支持本机 CLI 作为供应商：`claude`（Claude Code）、`codex`、`agy`（Antigravity）、`opencode`、`miyu`，装了就自动出现在供应商列表里，用它们已登录的额度
- 自动读取 [Miyu](https://github.com/SHORiN-KiWATA/Miyu) 的供应商配置（`~/.miyu/config/config.jsonc`），以 `miyu_<id>` 的名字只读导入，只带能看图的模型
- 支持多个 Provider、模型和 API Key
- 在多次启动之间轮询可用端点
- 请求失败后临时冷却对应端点并自动尝试下一个端点
- 在终端 TUI 中管理 Provider、模型、提示词和请求参数
- 使用 Markdown 语法解析结果，并转换为 Pango markup 显示

## 依赖

- Python 3
- `grim`
- `slurp`
- `gtk4`
- `python-gobject`
- `python-requests`
- `python-markdown-it-py`

在 Arch Linux 上安装运行依赖：

```bash
sudo pacman -S grim slurp gtk4 python-gobject python-requests python-markdown-it-py
```

## 安装

仓库中的 `wl-wordlens` 是可直接执行的单文件 Python 脚本：

```bash
install -Dm755 wl-wordlens ~/.local/bin/wl-wordlens
```

也可以使用 AUR 包 `wl-wordlens-git` 安装。

## 使用

启动截图翻译：

```bash
wl-wordlens
```

操作流程：

1. 使用鼠标选择要识别的屏幕区域。
2. 等待模型返回结果。
3. 在 GTK4 窗口中查看流式输出。
4. 按 `Esc` 或关闭窗口退出。

可用命令：

```text
wl-wordlens              启动截图翻译
wl-wordlens config       打开配置 TUI
wl-wordlens tui          打开配置 TUI
wl-wordlens status       显示当前配置摘要
wl-wordlens help         显示帮助
```

## 本机 CLI 与 Miyu 供应商

`wl-wordlens config` → “供应商和模型”里，带 `[CLI]` 标签的是 PATH 上找到的本机 CLI，带 `[Miyu]` 标签的是从 Miyu 配置镜像来的条目。两类都是只读、每次启动自动同步，只需要用 Tab 勾选模型，再在“配置多模态模型”里激活。

| 供应商 | 图片怎么送 |
|---|---|
| Claude Code (`claude`) | stream-json 内嵌 base64，流式输出 |
| Codex (`codex`) | `codex exec -i` 附件 |
| Antigravity (`agy`) | 临时图片文件，模型自己用工具查看，流式输出 |
| opencode / Miyu | 临时图片文件，模型自己用工具查看 |

Miyu 里 protocol 为 `claude-code` / `antigravity` / `codex` 的中转线也会映射成对应的本机 CLI；Anthropic Messages 和 Responses 协议的供应商不会导入（本工具只说 OpenAI chat 格式）。

## 配置

首次运行时会自动创建配置文件：

```text
~/.config/wordlens/state.json
```

可以通过环境变量指定其他位置：

```bash
WORDLENS_CONFIG=/path/to/state.json wl-wordlens
```

运行以下命令打开配置 TUI：

```bash
wl-wordlens config
```

配置 TUI 支持：

- 添加、编辑和删除 Provider
- 从 Provider 获取模型列表，并按组织浏览或搜索
- 勾选 Provider 下可用的模型
- 从多个 Provider、模型和 API Key 组成端点池
- 编辑 System Prompt 和 User Prompt
- 设置 `temperature` 和 `reasoning_effort`
- 保存全部修改，或放弃本次修改后退出

Provider 请求地址需要是OpenAI-compatible Chat Completions 接口；程序发送包含文本和 base64 PNG 图片的`messages`，并要求服务端返回 SSE 流。

### API Key

一个 Provider 可以配置多个 API Key。Key 之间可使用逗号或换行分隔：

```text
sk-key-1
sk-key-2, sk-key-3
```

也可以使用 `$env:变量名` 从环境变量读取一个或多个 Key：

```text
$env:OPENAI_API_KEYS
```

例如：

```bash
export OPENAI_API_KEYS='sk-key-1,sk-key-2'
wl-wordlens
```

每个 Provider、模型和 API Key 的组合都是一个独立端点。程序会持久化轮询位置；
遇到 `401`、`403`、`429`、配额或鉴权错误时冷却 10 分钟，遇到连接错误、
`408`、超时或 `5xx` 时冷却 2 分钟，然后尝试下一个端点。

## 缓存

端点轮询位置和冷却状态保存在：

```text
${XDG_CACHE_HOME:-~/.cache}/wordlens/scheduler.json
```

可以通过 `WORDLENS_SCHEDULER_CACHE` 指定其他文件：

```bash
WORDLENS_SCHEDULER_CACHE=/tmp/wordlens-scheduler.json wl-wordlens
```

## 项目结构

```text
wl-wordlens/
├── wl-wordlens
└── README.md
```
