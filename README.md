<p align="center"><img src="icon.png" width="128" alt="Termalo"></p>
<h1 align="center">Termalo</h1>
<p align="center">为终端 AI 工具准备的 macOS 终端 · A macOS terminal built for terminal AI tools</p>

<p align="center"><img src="docs/hero.jpg" alt="Termalo" width="100%"></p>

## 简介

Termalo 是一个 macOS 终端应用，给 Claude Code、Codex 这类在终端里运行的 AI 工具配了一个聊天式的输入框。

- **聊天式输入**：多行编辑、常用短语、排队发送，不用在终端里小心翼翼地敲回车。
- **按项目管理终端**：一个项目下开多个终端，侧边栏里一眼看到谁在工作、谁在等你、谁做完了。
- **项目共享记忆**：同一项目下的多个 AI 终端可以共享彼此的对话要点，Claude Code 和 Codex 之间也能互通。
- **界面语言**：简体中文、繁體中文、English、日本語、한국어。

<table>
<tr>
<td width="50%" valign="top"><img src="docs/projects.jpg" alt=""><br><b>按项目管理终端</b><br>一个项目下开多个终端，谁在工作、谁在等你、谁做完了，一眼可见。<br><sub>Terminals grouped by project, with live status at a glance.</sub></td>
<td width="50%" valign="top"><img src="docs/memory.jpg" alt=""><br><b>项目共享记忆</b><br>同一项目下的 AI 终端共享对话要点，Claude Code 与 Codex 互通。<br><sub>AI terminals in a project share what the others discussed.</sub></td>
</tr>
<tr>
<td width="50%" valign="top"><img src="docs/composer.jpg" alt=""><br><b>聊天式输入框</b><br>多行编辑、快捷指令、排队发送。<br><sub>A chat-style composer with snippets and a send queue.</sub></td>
<td width="50%" valign="top"><img src="docs/themes.jpg" alt=""><br><b>外观与终端配色</b><br>深色、浅色或跟随系统，终端配色可单独选择。<br><sub>Light and dark appearance with selectable terminal colour schemes.</sub></td>
</tr>
</table>

## 下载安装

到 [Releases](../../releases/latest) 页面下载：

| 你的 Mac | 下载哪个 |
|---|---|
| Apple 芯片（M1 及以后） | `Termalo-x.y.z-AppleSilicon.dmg` |
| Intel 芯片 | `Termalo-x.y.z-Intel.dmg` |

打开 dmg，把 Termalo 拖进“应用程序”即可。需要 macOS 12 或更高版本。

不确定是哪种芯片：点屏幕左上角  → “关于本机”，看“芯片”或“处理器”一栏。

## 隐私

Termalo 不收集任何数据，也没有自己的服务器。项目、设置和共享记忆都只保存在你本机的 `~/.termalo` 文件夹里。终端里运行的 AI 工具各自如何联网，由那些工具自己决定。

## 反馈

遇到问题或有建议，请到 [Issues](../../issues) 提出。

---

## English

Termalo is a macOS terminal app that adds a chat-style composer for AI tools that run in the terminal, such as Claude Code and Codex.

- **Chat-style input**: multi-line editing, saved snippets and a send queue.
- **Terminals grouped by project**: see at a glance which one is working, waiting for you, or finished.
- **Shared project memory**: AI terminals in the same project can share the key points of each other's conversations, across Claude Code and Codex.
- **Languages**: Simplified Chinese, Traditional Chinese, English, Japanese, Korean.

**Install**: download the dmg for your Mac from [Releases](../../releases/latest) (`AppleSilicon` for M-series, `Intel` for Intel Macs), open it and drag Termalo into Applications. Requires macOS 12 or later.

**Privacy**: Termalo collects no data and has no server. Everything is stored locally in `~/.termalo`.
