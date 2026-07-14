# wl-wordlens

Wayland 桌面截图识图翻译工具。拖选屏幕区域，AI 结合图片背景和上下文翻译内容，结果在浮动面板中实时显示。

## 依赖

### 系统包

```
grim slurp gtk4-layer-shell python-gobject python-requests
```

Arch Linux:

```bash
sudo pacman -S grim slurp gtk4-layer-shell python-gobject python-requests
```

### Python

- Python 3.12+
- `requests`
- `PyGObject` (gi)
- `markdown-it-py`

## 使用

```bash
wl-wordlens
```

1. 鼠标拖选屏幕上包含英文的区域
2. 浮动面板实时显示 AI 识图翻译结果
3. 按 `Esc` 或点 `✕` 关闭

## 配置

配置文件默认存放在：

```text
~/.config/wordlens/state.json
```

运行时的 endpoint 轮询位置和失败冷却记录存放在：

```text
${XDG_CACHE_HOME:-~/.cache}/wordlens/scheduler.json
```

打开配置 TUI：

```bash
wl-wordlens config
```

查看当前配置：

```bash
wl-wordlens status
```

默认 Provider 使用 opencodezen 的多模态 MiMo 模型：

```text
mimo-v2.5-free
```

TUI 支持：

- 三栏浏览、添加、编辑和删除 Provider
- 刷新、按组织浏览和搜索模型列表
- 使用 `Tab` 勾选 Provider 下可用的模型
- 配置由多个 Provider / 模型组成的多模态模型池
- 在主菜单统一保存，退出时可以放弃全部未保存修改
- 编辑 System Prompt 和 User Prompt
- 调整 temperature 和 reasoning_effort

Provider 的 `API Keys` 支持逗号或换行分隔，也可以使用 `$env:NAME` 引用环境变量。例如：

```text
sk-key-1
sk-key-2, sk-key-3
$env:OPENAI_API_KEYS
```

每个“Provider / 模型 / API Key”会成为一个等权 endpoint。`wl-wordlens` 在多次独立启动之间持久化轮询位置；遇到 `401`、`403` 或 `429` 时会将对应 endpoint 冷却 10 分钟，连接错误、`408` 和 `5xx` 冷却 2 分钟，并自动尝试下一个 endpoint。

## 技术细节

- **截图**: `slurp` 选区 + `grim` 区域截图
- **AI 模型**: 默认 opencodezen `mimo-v2.5-free`
- **API**: OpenAI-compatible 多模态 `/chat/completions`，SSE 流式传输
- **UI**: GTK4 + gtk4-layer-shell，Wayland overlay 层浮动面板
- **配置 UI**: curses TUI，运行 `wl-wordlens config` 打开
- **流式显示**: 后台线程解析 SSE，通过 `GLib.idle_add` 回调主线程更新 UI
- **Markdown 渲染**: 使用 `markdown-it-py` 解析 Markdown，转为 Pango markup 在 `Gtk.Label` 中渲染（标题、粗体、斜体、行内代码、列表、代码块、引用等）

## 项目结构

```
Wordlens/
├── wl-wordlens    # 单文件实现
└── README.md
```
