# HTML 批注与优化助手

![HTML 批注与优化助手产品预览](assets/cover.png)

网页右上角有三个按钮，怎么让 AI 只改其中一个？点中它，写下改法。工具会把元素路径、原文和要求放进同一份清单。

[![下载 macOS Apple Silicon](https://img.shields.io/badge/macOS-Apple_Silicon_Download-087565?style=for-the-badge)](https://github.com/plant116/html-review-assistant/releases/download/v1.2.0/mac-arm64.dmg) [![下载 Windows x64](https://img.shields.io/badge/Windows-x64_Download-5040C6?style=for-the-badge)](https://github.com/plant116/html-review-assistant/releases/download/v1.2.0/windows-x64.zip)　[版本说明与 SHA-256](https://github.com/plant116/html-review-assistant/releases/tag/v1.2.0) · [English](#english)

**[Mac 下载](https://github.com/plant116/html-review-assistant/releases/download/v1.2.0/mac-arm64.dmg)**　适用于 Apple 芯片。打开 DMG，拖入「应用程序」。此版使用临时签名，macOS 可能提示无法验证开发者。

**[Windows 下载](https://github.com/plant116/html-review-assistant/releases/download/v1.2.0/windows-x64.zip)**　适用于 x64。完整解压 ZIP，保留配套文件，运行目录里的同名 EXE。

## 一个按钮，怎么改得更清楚？

![按批注修改按钮的示意图](assets/compare.png)

1. **选中按钮。** 打开可信的本地 HTML，切到标注模式，点读书会看板右上角的「下载」。
2. **写下改法。** 输入「把下载改成导出名单，用深绿色背景和白字，保留原有下载逻辑」，点击「添加备注」。
3. **检查可读性。** 在「风格 → 设计体检」里，这个示例会提示文字对比度只有 2.61∶1，并提醒复核按钮悬停反馈。多界面看板可切到「全部界面」汇总。
4. **交给 AI。** 保存结果，得到带标注的 `.annotated.html` 和 `.changes.md`。把原 HTML 和清单一起交给 AI，可直接复制下面这句话。

> 请按清单中的元素路径和原文定位，只修改列出的项目。保留数据、事件绑定和其他区域的样式，完成后逐项说明改动。

批注只记录要求，只有实际应用的样式才会写入网页副本。工具不会自动把文件发给 AI。依赖外部资源的网页可能需要联网，分享前请检查源码和批注。

## 操作演示

![HTML 批注与优化助手分步演示](assets/demo.gif)

<details>
<summary>打开高清步骤截图</summary>

[1 打开本地 HTML](assets/step-1.png) · [2 点选「下载」按钮](assets/step-2.png) · [3 写下文案和配色要求](assets/step-3.png) · [4 核对批注记录](assets/step-4.png) · [5 查看设计体检建议](assets/step-5.png)

</details>

## English

Open a trusted local HTML file, select an element and leave a note. Check contrast and hover feedback, then save an annotated copy and a Markdown change list. Share the original and the list with your AI assistant after removing sensitive data. Notes do not automatically change the page.

[Download for Mac · Apple silicon](https://github.com/plant116/html-review-assistant/releases/download/v1.2.0/mac-arm64.dmg) · [Download for Windows · x64](https://github.com/plant116/html-review-assistant/releases/download/v1.2.0/windows-x64.zip)

Chinese interface. On Mac, drag the app into Applications. This build is ad hoc signed and macOS may warn that the developer cannot be verified. On Windows, extract the entire archive before launching the EXE.

---

如果它帮你少做了一轮返工，欢迎点右上角 **Star** 收藏。遇到问题请在 [Issues](https://github.com/plant116/html-review-assistant/issues) 留下系统版本、操作步骤和脱敏截图。

Carin · [MIT](LICENSE) · 另一个工具 [ PPT 排版与审阅 ](https://github.com/plant116/ppt-layout-review)
