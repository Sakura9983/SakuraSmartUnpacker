# SakuraSmartUnpacker

[简体中文](README.md) | [English](README_EN.md)

**SmartUnpacker v1.3.5 — 智能递归解压工具**

by 风掠雪  ·  更新日期：2026-12-23

SmartUnpacker 是一个面向 Windows 的本地递归解压工具，适合处理多层嵌套、分卷、伪装后缀和带密码的压缩包。全程本地运行，不联网、不上传文件。

本仓库只发布编译好的 Windows 成品，不公开源代码。

![SmartUnpacker 主界面](docs/screenshot.png)

## 功能特性

- 只处理添加的文件/文件夹，不自动扫描其他位置；文件夹支持原生多选，窗口打开后自动放大并居中（约 1500×960）。
- 按文件头识别真实格式，支持 RAR / ZIP / 7Z / TAR / GZ / BZ2 / XZ 等；文件头未命中时也尝试常见压缩后缀。
- 识别改名伪装包，以及图片、视频、音频、PDF 等容器中嵌入或尾部拼接的压缩包；7-Zip 直接打不开时会先截取有效 ZIP 区段为临时 ZIP 再解压；原始文件永不删除。
- 同一文件夹中多个伪装文件各含一部分分卷时，先把它们全部提取，再按分卷名和编号统一分组；完整组才解压，分组不跨文件夹。
- 受保护类型可配置：默认不递归解压 `.dll`、`.bytes`、`.dat` 以及 Office/OpenDocument/WPS 文档；原文件仍作为普通文件释放并保留。
- 特殊文件清单：记录受保护文件的路径、大小、文件头类型、层级、来源压缩包和处理结果；任务结束或停止时自动保存 CSV 到程序目录下的 `清单` 文件夹，界面可查看和导出。
- 多卷分组：`.partN.rar`、`.rar + .rNN`、`.zip + .zNN`、`.001` / `.zip.001` 等，整组只从第一卷处理一次。
- 密码候选逐层尝试，可沿用上一层密码，也可从文件夹名提取候选；默认不保存密码，勾选后才写入本地配置。
- 递归 1–50 层，可随时停止；每层解到同名文件夹，逐层保留，不合并、不压平。
- 两个独立删除开关：原压缩包、中间层压缩包；默认都关闭；只有成功验证的压缩包才可能被删除。
- 单个压缩包失败只跳过当前分支，其他任务继续；结束后输出失败/未完成清单。
- 总进度 + 当前阶段进度；读取压缩包、验证密码、扫描下一层、深度探测均显示明确阶段，并在可计算时显示百分比；深度探测默认关闭。
- 可选“单层文件数上限”：某层解出的文件数大于设定值时停止该分支的继续扫描/解压，优先于深度探测；默认关闭，默认 5000。
- 本地配置文件保存层数、开关、单层文件数上限、受保护类型列表、处理范围等；密码可选保存。

## 下载

最新版请在 **Releases** 页面下载：

https://github.com/Sakura9983/SakuraSmartUnpacker/releases/latest

仓库本身只包含发布说明、文档和许可证；成品程序会以 ZIP 附件形式发布在 Releases 中。

运行前准备：

- Windows 10/11 64 位
- 已安装 [7-Zip](https://www.7-zip.org/)
- 不需要 Python
- 不需要管理员权限，不联网

## 使用

1. 解压下载的 ZIP，保留整个 `SmartUnpacker` 文件夹。
2. 双击 `SmartUnpacker.exe`。
3. 添加处理范围，填写密码候选，设置递归层数、开关和受保护类型。
4. 开始解压；结束后用“失败清单”查看未完成项目，用“特殊文件清单”查看受保护文件清单。

详细说明见 [docs/使用说明.txt](docs/使用说明.txt) / [docs/USAGE_EN.txt](docs/USAGE_EN.txt)、[docs/版本说明.txt](docs/版本说明.txt) / [docs/VERSION_NOTES_EN.txt](docs/VERSION_NOTES_EN.txt)、[docs/更新日志.txt](docs/更新日志.txt) / [docs/CHANGELOG_EN.txt](docs/CHANGELOG_EN.txt)。

## 本地配置与隐私

- 配置保存到程序同目录的 `SmartUnpacker.config.json`。
- 最大递归层数、删除开关、提取密码开关、深度探测开关、受保护类型列表、处理范围等会自动保存。
- “记住解压码（仅本机）”默认关闭；只有勾选后才会把密码写入配置；取消勾选会清空配置中保存的密码。
- 密码以明文 JSON 保存，配置文件不要分享或提交。
- 打包/发布前请删除自己目录中的 `SmartUnpacker.config.json`。
- 任务生成的 `清单` 文件夹包含本机完整路径，也应在打包/发布前删除或排除。

## 第三方组件

Windows 发布包会带有 Python、Tcl/Tk、PyInstaller 等运行时组件；详情见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。7-Zip 不包含在本项目中，需要用户自行安装。

## 许可

本项目采用 **[PolyForm Noncommercial License 1.0.0](LICENSE)**。

- 允许个人、学习、研究、非营利等非商业用途。
- **禁止商业用途**，包括销售、付费分发、商业产品/服务集成等。
- 本许可证不是 OSI 开源许可证。
- 具体条款以 [LICENSE](LICENSE) 为准。

Required Notice: Copyright (c) 2026 风掠雪
