# wl-wordlens

`wl-wordlens` 是一个面向 Wayland 桌面的截图识图翻译工具。运行后框选屏幕区域
（niri 下用 niri 自带的截图界面，其它合成器用 `slurp` + `grim`），程序将图片发送到支持视觉输入的
OpenAI-compatible Chat Completions API，随后在 GTK4 窗口中流式显示结果。

## 功能

- niri（v25.11 及以上）下直接用 niri 自带的截图界面；其它 Wayland 合成器使用 `slurp` 和 `grim`
- 支持 OpenAI-compatible `/chat/completions` 接口
- 支持本机 CLI 作为供应商：`claude`（Claude Code）、`codex`、`agy`（Antigravity）、`opencode`、`litemiyu`、`miyu`，装了就自动出现在供应商列表里，用它们已登录的额度
- 自动读取 [LiteMiyu](https://github.com/miyu-agent/litemiyu)（`~/.config/litemiyu/config.toml`）和 [Miyu](https://github.com/miyu-agent/miyu)（`~/.miyu/etc/config.toml`）的供应商配置，以 `litemiyu_<id>`、`miyu_<id>` 的名字只读导入，只带能看图的模型。在 LiteMiyu 里配好供应商以后这里不用再配一遍
- 支持多个 Provider、模型和 API Key
- 在多次启动之间轮询可用端点
- 请求失败后临时冷却对应端点并自动尝试下一个端点
- 在终端 TUI 中管理 Provider、模型、提示词和请求参数
- 使用 Markdown 语法解析结果，并转换为 Pango markup 显示

## 依赖

- Python 3
- `grim`、`slurp`（niri v25.11 及以上不需要）
- `gtk4`
- `python-gobject`
- `python-requests`
- `python-markdown-it-py`

在 Arch Linux 上安装运行依赖：

```bash
sudo pacman -S grim slurp gtk4 python-gobject python-requests python-markdown-it-py
```

### 截图方式

检测到 `$NIRI_SOCKET` 且 niri 版本不低于 25.11 时，用 niri 自带的截图界面：程序连上 niri 的
事件流，打开截图界面并指定保存到临时目录，收到 `ScreenshotCaptured` 事件后读取这张图。截图界面里：

- 空格 / 回车确认，会翻译这张截图
- Esc 取消；niri 不会通知取消，程序最多再等 2 分钟后退出，期间再次运行 `wl-wordlens` 会直接替换掉它
- Ctrl+C 只复制到剪贴板、不写文件，这样的截图不会被翻译
- niri 的截图本身总会复制一份到剪贴板，这是 niri 的行为

想强制指定截图方式可以设置环境变量 `WORDLENS_CAPTURE=niri` 或 `WORDLENS_CAPTURE=grim`。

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

## 本机 CLI 与 LiteMiyu、Miyu 的供应商

`wl-wordlens config` → “供应商和模型”里，带 `[CLI]` 标签的是 PATH 上找到的本机 CLI，带 `[LiteMiyu]`、`[Miyu]` 标签的是从 LiteMiyu、Miyu 的配置镜像来的条目。几类都是只读、每次启动自动同步，只需要用 Tab 勾选模型，再在“配置多模态模型”里激活。

| 供应商 | 图片怎么送 |
|---|---|
| Claude Code (`claude`) | stream-json 内嵌 base64，流式输出 |
| Codex (`codex`) | `codex exec -i` 附件 |
| Antigravity (`agy`) | 临时图片文件，模型自己用工具查看，流式输出 |
| opencode / LiteMiyu (`litemiyu`) | 临时图片文件，模型自己用工具查看 |
| Miyu (`miyu`) | `miyu ask --file` 附件 |

从 LiteMiyu、Miyu 导入的只有 OpenAI chat 接口的供应商（本工具只说这一种格式），Anthropic Messages 和 Responses 接口的不会导入。没写地址的供应商照它们缓存的模型目录取地址；模型是配置里写了的加上它们拉过的列表，目录里查得到、又不收图片的模型不带。读这两份配置（TOML）要 Python 3.11 以上。

用 `litemiyu` 这个本机 CLI 时，每翻译一次 LiteMiyu 的会话列表里会多一个会话；想避免的话用上面导入的供应商。旧版 Miyu（0.7.x）不再支持。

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
