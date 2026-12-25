# 麟匠电气设计工作台 · 发布页（仅软件成品，不含源码）

> 柜内布局 · 导轨线槽 · 接线 · 电气原理图 · **PLC 梯形图（电气图 → 西门子 S7 I/Q 梯形图 / SCL / I/O 表）** · 通电仿真 · 三维预览 · 生成 EPLAN 原生工程（.elk）
> 作者：Julian · wangjunlin0824@163.com · Copyright © 2026 Julian. All rights reserved.

**本仓库只发布打包好的软件成品与更新清单（GitHub Releases + 根目录 update.json），不存放源代码。**

> **免责声明**：本软件为独立第三方工具，与 EPLAN GmbH & Co. KG 无任何关联，未获其认可或赞助。EPLAN、EPLAN Electric P8 是 EPLAN GmbH & Co. KG 的注册商标。工程导出兼容仅在用户自行合法安装并取得有效授权的 EPLAN 环境下提供；用户自行导入的第三方宏与器件数据，其权利归原厂商所有。

## 下载最新版本

| 文件 | 说明 |
| --- | --- |
| `LinCraft-Workbench.exe` | 桌面软件版单文件（Windows 10/11 x64，已内置 .NET 与页面；下载后改名为 `麟匠工作台.exe`，放进程序目录即可；首次使用请搭配下方便携版压缩包里的 `WebView2Runtime` 文件夹，或系统已安装 WebView2 Runtime） |
| `LinCraft-Workbench_v1.13.0_portable.zip` | 便携版压缩包（解压得到 `麟匠工作台_v1.13.0` 文件夹：exe + 内置 WebView2 运行时 + 使用说明 + 升级说明），发给新用户用这个；**不含 license.dat** |
| `update.json` | 在线更新清单（ECDSA P-256 签名；软件自动读取，无需手动下载） |

> 资产文件用 ASCII 名（`LinCraft-*`），是因为 GitHub 会把中文资产名替换成 `.` 或删掉；程序下载后在本机仍保存为 `麟匠工作台.exe`，用户无感。

## 升级方式

- **v1.11.2 及以上（含 v1.12.0）**：打开软件 →「⚙ 设置 → 关于 → 软件更新」点「检查更新」→「下载并安装更新」→「立即重启并更新」。下载使用多源加速（多个镜像分片并行 + 官方源兜底，约 2 分钟），程序自动替换并重启，项目、设置、自定义器件库与授权全部保留。
- **v1.13.0 改名说明**：升级后程序文件内容已是新版，但自动更新只替换文件内容、不改程序文件名，所以文件名可能仍是旧的 `EPLAN工作台.exe`；界面、标题、关于页显示的都是新名 **麟匠电气设计工作台 v1.13.0**。建议手动把 exe 改名为 `麟匠工作台.exe`，并更新桌面快捷方式。新装用户直接用便携版 zip，文件名即新名。
- **v1.10.0 / v1.11.0 升级到 v1.13.0（需要手动下载一次）**：这两个版本的更新器只有 GitHub 直连，国内下载很慢（约 3–13 KB/s），请用下面的镜像链接手动下载新版，以后就能用加速一键升级：
  - 便携版：`https://gh-proxy.com/https://github.com/Jwang0824/eplan-workbench/releases/download/v1.13.0/LinCraft-Workbench_v1.13.0_portable.zip`（约 372 MB，解压后把旧目录的 `license.dat` 放到新 `麟匠工作台.exe` 同级）
  - 只换 exe：`https://gh-proxy.com/https://github.com/Jwang0824/eplan-workbench/releases/download/v1.13.0/LinCraft-Workbench.exe`（改名为 `麟匠工作台.exe` 覆盖旧 exe）
  - 备用镜像前缀：`gh-proxy.org`、`ghfile.geekertao.top`、`ghproxy.imciel.com`（把 `gh-proxy.com/` 换掉即可）
- **v1.9.0 及更早**：没有自动更新。关闭旧软件 → 备份旧目录 `license.dat` → 解压新版便携版 zip 到新文件夹 → 把 `license.dat` 复制到新 `麟匠工作台.exe` 同级 → 双击新版 exe。授权绑定机器码，同一台电脑继续有效，无需重新申请。
- 自动更新只替换程序 exe；`WebView2Runtime` 文件夹、`license.dat` 与 `%LOCALAPPDATA%\EPLAN工作台\` 下的项目 / 设置 / 备份 / 自定义器件库均不会被改动（该数据目录沿用旧名仅为兼容旧版授权与数据，不影响对外品牌）。

## 更新源（程序内置，自动依次尝试）

1. `https://raw.githubusercontent.com/Jwang0824/eplan-workbench/main/update.json`
2. `https://github.com/Jwang0824/eplan-workbench/releases/latest/download/update.json`
3. `https://api.github.com/repos/Jwang0824/eplan-workbench/releases/latest` → 资产 `update.json`

> 仓库名 `eplan-workbench` 与清单产品标识 `eplan-workbench` 是旧版客户端内置的兼容标识，改名会使已装用户的自动更新中断，因此保持不变；品牌展示以「麟匠电气设计工作台」为准。

安装包下载：v1.11.2 起并行探测多个 GitHub Releases 加速镜像（gh-proxy.com / gh-proxy.org / ghfile.geekertao.top / ghproxy.imciel.com / ghfast.top / ghproxy.net / mirror.ghproxy.com / gh.llkk.cc）与官方直链 / API 资产地址，按实测速度分配并发、256 KB 分片并行下载。清单与安装包全程受 ECDSA P-256 签名与 SHA-256 校验保护：任何线路下载的数据最后都要通过清单里签名的 SHA-256 与文件大小核对，不符即删除并拒绝安装。

## 当前版本更新说明

- 品牌与合规：产品更名为「麟匠电气设计工作台」（简称麟匠工作台，英文 LinCraft），程序文件为 麟匠工作台.exe / 麟匠工作台.html；界面标题、图纸标题栏、导出文件名、发布页与使用说明同步更新。
- 关于页 / 设置→关于 / 器件库页脚 / 安装包说明新增免责声明：本软件为独立第三方工具，与 EPLAN GmbH & Co. KG 无任何关联，未获其认可或赞助；EPLAN、EPLAN Electric P8 是 EPLAN GmbH & Co. KG 的注册商标；工程导出兼容仅在用户自行合法安装并授权 EPLAN 的环境下提供；用户导入的第三方宏与器件数据权利归原厂商。
- 数据与升级完全兼容：项目文件、授权（EW1. 授权码 / license.dat）、设置、备份、自定义器件库、本地数据目录与在线更新源 URL 均不变，老用户可一键升级或手动覆盖。
- 新用户下载 麟匠工作台_v1.13.0 便携版压缩包（解压即用，不含 license.dat）；已有用户推荐在软件内「设置 → 关于 → 软件更新」一键升级。

## 历史版本

见本仓库 [Releases](../../releases) 页面（每个版本都附带签名过的 `update.json` 与安装包）。

## 授权

- 软件为授权制：未激活可浏览与编辑，保存 / 导出 / 生成 EPLAN 工程前会提示激活。
- 授权与电脑机器码绑定（CPU + 主板 + 系统盘序列号）；换电脑需重新签发。
- 激活方式：点顶栏「授权」查看本机机器码 → 联系作者获取授权码或 `license.dat` → 粘贴激活 / 放到 exe 同目录。
- 授权文件、授权码与旧版完全通用，升级 / 改名无需重新申请。

## 商标与数据声明

- EPLAN、EPLAN Electric P8 是 EPLAN GmbH & Co. KG 的注册商标；本软件对 EPLAN 名称与工程格式的引用仅用于说明兼容性，不表示任何关联、认可或赞助。
- 软件内置器件库的外形与引脚图由作者自行绘制；用户自行导入的 EPLAN 宏（.ema / .emp）与第三方器件数据仅保存在用户本机，本软件不再分发，其权利归原厂商所有。
- 器件参数与引脚说明仅供参考，请以厂商官方手册为准。
