# EPLAN 工作台 · 发布页（仅软件成品，不含源码）

> 柜内布局 · 导轨线槽 · 接线 · 电气原理图 · 通电仿真 · 三维预览 · 生成 EPLAN 原生工程（.elk）
> 作者：Julian · wangjunlin0824@163.com · Copyright © 2026 Julian. All rights reserved.

**本仓库只发布打包好的软件成品与更新清单（GitHub Releases + 根目录 update.json），不存放源代码。**

## 下载最新版本

| 文件 | 说明 |
| --- | --- |
| `EPLAN-Workbench.exe` | 桌面软件版单文件（Windows 10/11 x64，已内置 .NET 与页面；下载后改名为 `EPLAN工作台.exe`，放进程序目录即可；首次使用请搭配下方便携版压缩包里的 `WebView2Runtime` 文件夹，或系统已安装 WebView2 Runtime） |
| `EPLAN-Workbench_v1.11.2_portable.zip` | 便携版压缩包（解压得到 `EPLAN工作台_v1.11.2` 文件夹：exe + 内置 WebView2 运行时 + 使用说明 + 升级说明），发给新用户用这个；**不含 license.dat** |
| `update.json` | 在线更新清单（ECDSA P-256 签名；软件自动读取，无需手动下载） |

## 升级方式

- **v1.11.2 及以上**：打开软件 →「⚙ 设置 → 关于 → 软件更新」点「检查更新」→「下载并安装更新」→「立即重启并更新」。下载使用多源加速（多个镜像分片并行 + 官方源兜底，47.5 MB 约 2 分钟），程序自动替换并重启，项目、设置、自定义器件库与授权全部保留。
- **v1.10.0 / v1.11.0 升级到 v1.11.2（需要手动下载一次）**：这两个版本的更新器只有 GitHub 直连，国内下载很慢（约 3–13 KB/s），请用下面的镜像链接手动下载新版，以后就能用加速一键升级：
  - 便携版：`https://gh-proxy.com/https://github.com/Jwang0824/eplan-workbench/releases/download/v1.11.2/EPLAN-Workbench_v1.11.2_portable.zip`（约 372 MB，解压后把旧目录的 `license.dat` 放到新 `EPLAN工作台.exe` 同级）
  - 只换 exe：`https://gh-proxy.com/https://github.com/Jwang0824/eplan-workbench/releases/download/v1.11.2/EPLAN-Workbench.exe`（改名为 `EPLAN工作台.exe` 覆盖旧 exe）
  - 备用镜像前缀：`gh-proxy.org`、`ghfile.geekertao.top`、`ghproxy.imciel.com`（把 `gh-proxy.com/` 换掉即可）
- **v1.9.0 及更早**：没有自动更新。关闭旧软件 → 备份旧目录 `license.dat` → 解压新版便携版 zip 到新文件夹 → 把 `license.dat` 复制到新 `EPLAN工作台.exe` 同级 → 双击新版 exe。授权绑定机器码，同一台电脑继续有效，无需重新申请。
- 自动更新只替换程序 exe；`WebView2Runtime` 文件夹、`license.dat` 不会被改动。

## 更新源（程序内置，自动依次尝试）

1. `https://raw.githubusercontent.com/Jwang0824/eplan-workbench/main/update.json`
2. `https://github.com/Jwang0824/eplan-workbench/releases/latest/download/update.json`
3. `https://api.github.com/repos/Jwang0824/eplan-workbench/releases/latest` → 资产 `update.json`

安装包下载：v1.11.2 起并行探测多个 GitHub Releases 加速镜像（gh-proxy.com / gh-proxy.org / ghfile.geekertao.top / ghproxy.imciel.com / ghfast.top / ghproxy.net / mirror.ghproxy.com / gh.llkk.cc）与官方直链 / API 资产地址，按实测速度分配并发、256 KB 分片并行下载。清单与安装包全程受 ECDSA P-256 签名与 SHA-256 校验保护：任何线路下载的数据最后都要通过清单里签名的 SHA-256 与文件大小核对，不符即删除并拒绝安装。

## 当前版本更新说明

- 在线更新下载大幅加速：新增多源加速引擎——并行探测 8 个 GitHub Releases 加速镜像与官方直链 / API 源，按实测速度分配 10 个并发连接、256 KB 分片并行下载；连续失败或过慢（15 秒没下完一个分片）的线路自动冷却并切换。实测 47.5 MB 安装包从数小时缩短到约 2 分钟。
- 更新卡片新增实时下载速度、剩余时间与当前线路；开始下载先显示「正在探测最快下载线路」。
- 内容校验不变：任何线路下载的数据都要通过清单里 ECDSA 签名保护的 SHA-256 与文件大小校验，镜像返回错误内容会被删除并拒绝安装。
- 兜底与修复：线路都不支持分段下载时自动退回单流顺序下载（同样先镜像后官方）；自动清理更新缓存里残留的 .part 文件，.part 被占用时改用带进程号的文件名。

## 历史版本

见本仓库 [Releases](../../releases) 页面（每个版本都附带签名过的 `update.json` 与 `EPLAN-Workbench.exe`）。

## 授权

- 软件为授权制：未激活可浏览与编辑，保存 / 导出 / 生成 EPLAN 工程前会提示激活。
- 授权与电脑机器码绑定（CPU + 主板 + 系统盘序列号）；换电脑需重新签发。
- 激活方式：点顶栏「授权」查看本机机器码 → 联系作者获取授权码或 `license.dat` → 粘贴激活 / 放到 exe 同目录。
