<p align="center">
  <img src="assets/readme-banner.webp" alt="Ink To Card：按手写笔色标记脑图卡片，支持自动跟随和批量处理" width="100%">
</p>

<p align="center">
  <a href="LICENSE"><img alt="非商业许可" src="https://img.shields.io/badge/license-Noncommercial-285dc5?style=flat-square"></a>
  <a href="https://github.com/642827083/Ink-To-Card/releases/latest"><img alt="正式版 1.0.9" src="https://img.shields.io/badge/release-v1.0.9-285dc5?style=flat-square"></a>
  <img alt="MarginNote 4.2.3+" src="https://img.shields.io/badge/MarginNote-4.2.3%2B-142344?style=flat-square">
  <img alt="macOS | iPadOS" src="https://img.shields.io/badge/platform-macOS%20%7C%20iPadOS-1d2a4a?style=flat-square">
</p>

<p align="center"><b>简体中文</b> · <a href="README.en.md">English</a></p>

<h1 align="center">Ink To Card</h1>

**Ink To Card** 是一个 MarginNote 经典插件，读取每张卡片最后一条手写绘图中的普通笔颜色，按学习集的映射为脑图卡片上色。适合用笔色标记错题、完成情况或复习优先级，识别在本机完成。

## ✨ 当前功能

| 功能 | 说明 |
| --- | --- |
| **按笔色改色** | 可选择红色触发、主要颜色或颜色优先级。足量的黑、白、灰笔迹可使用单独的「无彩色书写」映射。 |
| **按学习集设置映射** | 为不同笔色选择卡片色号 1–16，也可用「取当前卡色」抓取现有样式。初次安装时各项均不触发。 |
| **自动跟随** | 单选卡片后持续跟踪。写完并保存笔迹后，插件会等绘图稳定再按规则改色。双击插件图标可开关自动跟随。 |
| **批量处理** | 支持选中卡片、直接下级和全部下级。下级处理排除所选卡片自身，多选范围会合并去重。处理可取消，已改色的卡片可逐张撤销。 |
| **检查手写来源** | 查看插件读取的批注和普通笔笔迹。遇到不支持的格式时，可手动导出绘图样本。 |

## 🚀 安装与使用

1. 使用 **MarginNote 4.2.3 或以上**，在扩展设置开启「允许未认证的扩展」。
2. 从 [GitHub Releases](https://github.com/642827083/Ink-To-Card/releases/latest) 下载最新 **.mnaddon**，用 MarginNote 打开并按提示安装。
3. 打开学习集，选中一张带有手写绘图的卡片，再点击插件图标打开面板。

## 🧭 用法速查

| 我要做什么 | 在哪里操作 |
| --- | --- |
| **用红笔标记错题** | 在「颜色映射」为红色设置卡片颜色，再选择「有红色就设为红色」。达到最低笔迹量即可触发。 |
| **用黑笔或灰笔标记状态** | 在「无彩色书写」设置卡片颜色。只有普通笔笔迹达到最低量且没有彩色时才触发。 |
| **立即处理当前卡片** | 点击「立即识别并改色」。启用「自动跟随笔色」后，收起面板也会继续跟踪当前卡片。 |
| **处理一组卡片** | 展开「批量处理」，按需要选择选中卡片、下一级或全部下级。 |
| **排查为什么没改色** | 点击「检查手写来源」。如果仍需排查，可手动导出样本，并选择是否分享到社区。 |

## 🔒 数据与兼容性

- 所有识别在本机完成，无需 AI、API Key 或 MN Utils。手动导出的 JSON 包含所选绘图的完整数据，分享前请先确认内容。
- 识别以最后一条已保存的手写绘图为准。普通图片、文档画布笔迹和独立脑图草稿不参与识别。只有马克笔、媒体缺失或格式不支持时会保留原色。
- 分析按普通笔的近似可见面积计算。卡片实际显示的颜色取决于学习集色板和卡片样式。

## 🛠 开发

```bash
npm ci
npm run check
npm test
npm run build
npm run build:release
```

开发构建生成 `Ink To Card Test.mnaddon`。正式构建拒绝 `0.0.0` 和覆盖同名安装包。定位与手写媒体能力见 [卡片焦点与手写 API 核对](docs/focus-and-handwriting-api.md)。修改笔迹功能后，仍需在 MarginNote 真机验证。

## 💬 说明与反馈

使用反馈可发到 [MarginNote 中文社区帖子](https://bbs.marginnote.com.cn/t/topic/68658/)。

## 🙏 致谢

- [mn-docs](https://mn-docs.museday.top)——社区维护的 MarginNote 插件 API 文档。
- MarginNote 团队与 [MarginNote 中文社区](https://bbs.marginnote.com.cn)。

## 📄 许可

[非商业许可](LICENSE) © 2026 [乔木Joe](https://github.com/642827083)。
