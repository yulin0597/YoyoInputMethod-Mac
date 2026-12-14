# 又又输入法（macOS 原生版）

> **本仓库为官方安装包分发仓（Releases Only），不包含源代码。**  
> 所有发布包均通过 Apple Developer ID 签名与 Apple 官方公证（Notarized），macOS 桌面端全功能免费。

---

## 立即下载

- **最新版一键安装包（Apple Silicon / macOS 14.0+）**：  
  👉 [下载 YoyoInputMethod-arm64.pkg（永久最新直链）](https://github.com/yulin0597/YoyoInputMethod-Mac/releases/latest/download/YoyoInputMethod-arm64.pkg)
- **全部历史版本与校验值（SHA-256）**：  
  👉 [查看 GitHub Releases](https://github.com/yulin0597/YoyoInputMethod-Mac/releases)

*(安装包已内置 28.8 MB 万象精修词库与 365 MB LTS 简体语法模型，约 420 MB，安装后 100% 离线开箱即用。)*

---

## 安装与启用步骤

1. 下载并双击打开 **`YoyoInputMethod-arm64.pkg`**，按向导完成安装（自动安装至 `/Library/Input Methods/YoyoInputMethod.app` 并部署语法模型）。
2. 打开 **系统设置 → 键盘 → 文字输入（输入法）→ 编辑 → `+`**。
3. 在 **「简体中文」** 下选择添加 **「又又输入法」**。
4. 切换到「又又输入法」即可在任意应用中打字；点击菜单栏「又」图标 → **「偏好设置与个人词库…」** 可切换输入方案与习惯设置。

---

## 核心特性

- **100% 本地离线优先**：绝不联网上传用户输入，无广告、无后台联网权限；个人词库、个人英文词、上文搭配与匿名统计默认开启，可随时一键关闭或清空。
- **全拼 + 5 套双拼全覆盖**：原生支持全拼、自然码、小鹤双拼、智能 ABC、拼音加加、紫光双拼，以及 11 组模糊音。
- **172 万万象精修词库 + 365 MB LTS 语法模型**：长句整句直出、错音正音提示、免切模式叠字/合体字拆字直出、生僻字注音与数字后量词调频。
- **实体键盘分层纠错**：针对实体键盘优化的相邻乱序、同键连击去重、漏键补全与低先验邻键兜底，严格保护正常拼写零误纠。
- **流畅中英混输与网址直通**：支持句中中英混输、品牌+型号连打、`amazon.com` / `abc.com` / `name@gmail.com` 半角直通不断词、可选中英混输自动加空格。
- **120Hz 原生跟手体验**：纯 AppKit 常驻单画布浮窗，零按键期视图删建；长按 `⌥` 呼出常用语 / 符号 / 表情 / 最近输入快捷面板（支持右键标记不精准输入）。
- **词库互通与个人数据资产**：支持导入又又 iOS 备份、Rime/鼠须管（`.dict.yaml` / `.userdb.txt` / `custom_phrase.txt`）、搜狗 `.scel`、百度与 TXT/TSV 词库，以及本地输入日志归档导出。

---

## 反馈与问题提交

使用中遇到任何候选排序不精准或体验问题，欢迎在本仓库 [Issues](https://github.com/yulin0597/YoyoInputMethod-Mac/issues) 提交反馈（可直接从偏好设置「最近输入与错例」导出 Markdown/JSON 错例报告）。

---

## 开源数据与组件致谢

本软件发行包严格遵循宽松开源许可（0 GPL-3.0）：
- **万象词库数据与简体语法模型**：CC BY 4.0（`amzxyz/rime-wanxiang-data`、`amzxyz/RIME-LMDG`）
- **librime / librime-octagram / marisa-trie**：BSD-3-Clause / BSD-2-Clause
- **Unicode Emoji CLDR 数据**：Unicode License v3
