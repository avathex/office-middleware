# Browser Office Embed Middleware (Rust Edition)

> 🤖 **Note**: 本项目由 AI 辅助开发完成 (Powered by AI)。

基于 Rust 打造的高性能、高稳定性浏览器 Office 嵌入中间件。

本项目旨在提供一个轻量级、原生级别的解决方案，将本地 Microsoft Office (Word) 窗口无缝嵌入到 Chrome、Edge 等现代浏览器中，支持双向交互与控制。

## ✨ 核心内容 (Key Features)

### 1. 🚀 极致性能与安全 (Powered by Rust)
- 采用 **Rust** 语言重写，告别 C#/.NET 的庞大运行时依赖。
- **零 GC** (垃圾回收) 停顿，内存占用极低。
- 内存安全保证，彻底杜绝空指针引用和内存泄漏导致的崩溃。

### 2. 🌐 多浏览器多实例并行 (Multi-Instance Support)
- **真正的并行支持**：支持同时在 Chrome、Edge 等多个浏览器窗口中打开 Office 文档。
- **独立隔离**：每个浏览器连接拥有独立的 Office 控制器和 COM 线程，互不干扰，稳定性倍增。
- **智能抢占与重连**：支持浏览器刷新后的自动重连与窗口接管。

### 3. 🖼️ 无缝 UI 融合
- **精准裁剪**：通过 Win32 Region 技术，实现 Office 窗口在浏览器 DOM 元素内的精准嵌入。
- **模态遮罩支持**：当 Office 弹出保存等模态对话框时，自动在浏览器层同步显示遮罩，防止误操作。
- **Ribbon 菜单控制**：支持动态隐藏/显示 Office Ribbon 菜单栏，最大化文档编辑区域。

### 4. 🔌 强大的 WebSocket API
提供全功能的 WebSocket 控制接口，前端只需几行代码即可对接：
- **Open**: 打开本地或网络 URL 文档（自动下载）。
- **Save**: 保存文档到本地或上传到服务器。
- **Stamp**: 在指定位置插入图片签章。
- **Resize**: 实时同步窗口大小。
- **Dialog**: 模态对话框状态同步。

## 📸 运行效果 (Screenshots)

### Google Chrome 测试效果
在 Chrome 浏览器中完美嵌入，支持复杂的文档编辑。
![Google Chrome Test](./google.png)

### Microsoft Edge 测试效果
同时在 Edge 浏览器中打开另一个文档，互不冲突。
![Microsoft Edge Test](./edge.png)


---
*Developed with ❤️ in Rust & AI*
