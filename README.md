# Mac Editor

轻量级 macOS 桌面代码编辑器，基于 Tauri 2 + React 19 + CodeMirror 6。专注本地文件、快速编辑和可靠保存，不依赖账号与云端服务。

## 功能

- **多标签页编辑** — 支持触控板横滑、鼠标滚轮和边缘箭头浏览标签，可拖拽排序或双击重命名（同步重命名磁盘文件）
- **语法高亮** — 30+ 种语言，自动检测文件类型并按需加载对应解析器
- **内容语言检测** — 集成 VS Code 使用的本地语言检测模型，未命名或无法通过文件名识别的文本在输入/粘贴后自动选择高亮；语言菜单可切换自动检测或手动指定，重启后保留选择
- **Markdown 预览** — 三种模式（纯代码 / 分屏 / 预览全屏）单按钮循环切换，支持本地图片、页内锚点跳转
- **搜索 & 替换** — 正则、大小写、转义序列、全部替换
- **快速导航** — 工具栏与快捷键支持查找（⌘F）、跳转到行（⌘G）和标签切换
- **多光标编辑** — Cmd+Click、Cmd 拖动列选区、列选择、相邻行光标
- **行标记** — 点击行号标记整行（类 Notepad++）
- **按行去重** — 类似 SQL DISTINCT，选中行或全文去重
- **不可见字符** — 空格/Tab/换行符显示切换
- **编码自动检测与保存** — 基于 chardetng 识别编码，按原始编码回写（GBK/Shift-JIS 等不被转成 UTF-8）
- **最近文件** — 快速重新打开近期编辑的文件
- **桌面状态反馈** — 窗口标题显示当前文件和修改状态，打开、保存、拖放失败提供可见提示
- **关闭保存确认** — 关闭 tab 或窗口时逐个询问是否保存（Excel 风格）
- **会话恢复** — 重启后恢复标签页、编辑内容与当前页面，支持恢复数据备份
- **文件拖放打开** — 从 Finder 拖入文件直接打开
- **Finder 打开方式** — 在 Finder 中用 mac-editor 打开任意文件
- **Todo List** — 固定 Todo 标签页，支持新建、编辑、完成、删除、按创建日期分组及创建/完成时间记录，本地 JSON 持久化

## 安装

下载 `mac-editor_x.y.z_aarch64.dmg`，打开后将 `mac-editor.app` 拖入 `Applications` 文件夹。

### 首次打开提示"已损坏，无法打开"？

由于本应用未经过 Apple 付费签名与公证，macOS Gatekeeper 会拦截来自网络下载的未签名应用。这不代表应用真的损坏，在终端执行以下命令即可解除：

```bash
sudo xattr -rd com.apple.quarantine /Applications/mac-editor.app
```

执行后再次打开应用即可正常使用。

## 开发

```bash
npm install
npm run tauri dev    # 桌面 App
npm run dev          # 纯浏览器（文件 I/O 不可用）
npm test             # 检测策略、标签状态、Worker 客户端及实际模型测试
npm run test:browser # 需要本机 Chrome；构建后验证识别、撤销、选区及本地模型加载
```

内容检测使用 [VS Code 开源模型](https://github.com/microsoft/vscode-languagedetection)，模型资源随应用打包并在本地 Worker 中运行；短文本和候选接近时可能需要继续输入或手动选择。相关许可随构建附在 `licenses/vscode-languagedetection.txt`。

## 构建

```bash
npm run tauri build
```

构建产物位于 `src-tauri/target/release/bundle/`。

## Todo 数据

Todo 数据保存在 Tauri 应用数据目录的 `todos.json` 中。macOS 默认位置通常为：

```text
~/Library/Application Support/com.bilibili.mac-editor/todos.json
```

同目录的 `todos.json.bak` 保存上一次数据。正常重启和覆盖安装新版本不会清除这些文件；首次从 Demo 升级时会自动迁移原有 WebView 数据。

## 技术栈

| 层 | 技术 |
|----|------|
| 桌面框架 | Tauri 2 (Rust) |
| 前端 | React 19 + TypeScript |
| 编辑器 | CodeMirror 6 |
| 状态管理 | Zustand 5 |
| 构建 | Vite 7 |
| 编码检测 | chardetng (Rust) |

## 版本

当前版本：**v1.3.1** — 标签栏滚动与圆角选区，详见 [CHANGELOG.md](CHANGELOG.md)




## Star History

<a href="https://www.star-history.com/?repos=ssksisland%2Fmac-editor&type=timeline&legend=top-left">
 <picture>
   <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/chart?repos=ssksisland/mac-editor&type=timeline&theme=dark&legend=top-left" />
   <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/chart?repos=ssksisland/mac-editor&type=timeline&legend=top-left" />
   <img alt="Star History Chart" src="https://api.star-history.com/chart?repos=ssksisland/mac-editor&type=timeline&legend=top-left" />
 </picture>
</a>
