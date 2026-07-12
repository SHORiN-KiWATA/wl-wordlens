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

- 选择 / 编辑 Provider
- 刷新和搜索模型列表
- 手动设置模型名
- 编辑 System Prompt 和 User Prompt
- 调整 temperature 和 reasoning_effort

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
