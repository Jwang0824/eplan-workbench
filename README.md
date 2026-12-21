# EPLAN 工作台 · 发布页（仅软件成品，不含源码）

> 柜内布局 · 导轨线槽 · 接线 · 电气原理图 · 通电仿真 · 三维预览 · 生成 EPLAN 原生工程（.elk）
> 作者：Julian · wangjunlin0824@163.com · Copyright © 2026 Julian. All rights reserved.

**本仓库只发布打包好的软件成品与更新清单（GitHub Releases + 根目录 update.json），不存放源代码。**

## 下载最新版本

| 文件 | 说明 |
| --- | --- |
| `EPLAN-Workbench.exe` | 桌面软件版单文件（Windows 10/11 x64，已内置 .NET 与页面；下载后改名为 `EPLAN工作台.exe`，放进程序目录即可；首次使用请搭配下方便携版压缩包里的 `WebView2Runtime` 文件夹，或系统已安装 WebView2 Runtime） |
| `EPLAN-Workbench_v1.10.0_portable.zip` | 便携版压缩包（解压得到 `EPLAN工作台_v1.10.0` 文件夹：exe + 内置 WebView2 运行时 + 使用说明 + 升级说明），发给新用户用这个；**不含 license.dat** |
| `update.json` | 在线更新清单（ECDSA P-256 签名；软件自动读取，无需手动下载） |

## 从 v1.8.0 / v1.9.0 升级

- **v1.10.0 起**：打开软件 →「⚙ 设置 → 关于 → 软件更新」点「检查更新」→「下载并安装更新」→「立即重启并更新」，程序自动替换并重启，项目、设置、自定义器件库与授权全部保留。
- **v1.8.0 / v1.9.0 手动升级**：关闭旧软件 → 把旧文件夹里的 `license.dat` 备份出来 → 解压新版便携版 zip 到新文件夹 → 把 `license.dat` 复制到新 `EPLAN工作台.exe` 同级 → 双击新版 exe。授权绑定机器码，同一台电脑继续有效，无需重新申请。
- 自动更新只替换程序 exe；`WebView2Runtime` 文件夹、`license.dat` 不会被改动。

## 更新源（程序内置，自动依次尝试）

1. `https://raw.githubusercontent.com/Jwang0824/eplan-workbench/main/update.json`
2. `https://github.com/Jwang0824/eplan-workbench/releases/latest/download/update.json`
3. `https://api.github.com/repos/Jwang0824/eplan-workbench/releases/latest` → 资产 `update.json`

安装包下载地址也有两个（GitHub 直链 + API 资产地址），清单带 ECDSA P-256 签名，安装包下载后核对 SHA-256，全部通过才允许安装。

## 当前版本更新说明

- 新增「在线检查更新与一键自动升级」（桌面版，基于 GitHub Releases）：启动后自动检查一次，也可在「⚙ 设置 → 关于 → 软件更新」手动检查。
- 更新清单 update.json 带 ECDSA P-256 数字签名，程序内置公钥验签；安装包下载后核对 SHA-256 与文件大小，全部通过才允许安装。
- 点「下载并安装更新」显示实时进度（可取消），下载校验完成后点「立即重启并更新」，软件自动关闭、替换程序并重新启动，启动后提示更新成功。
- 只替换程序本身：项目、自动备份、设置、自定义器件库、自定义引脚与授权文件全部保留；离线或 GitHub 访问不畅时不影响正常使用。
- 「设置」新增「启动后自动检查更新」开关；网页版「关于」页显示发布页链接。
- 同步包含 v1.9.0 全部功能：导轨 / 线槽拖动改长短与 Ctrl+C/V 复制粘贴、松下 PLC / 触摸屏 / 变频器 / 传感器 20 个型号、自定义器件自定义引脚、EPLAN 官网宏下载链接、柜外设备现场线长度自定义。

## 历史版本

见本仓库 [Releases](../../releases) 页面（每个版本都附带签名过的 `update.json` 与 `EPLAN-Workbench.exe`）。

## 授权

- 软件为授权制：未激活可浏览与编辑，保存 / 导出 / 生成 EPLAN 工程前会提示激活。
- 授权与电脑机器码绑定（CPU + 主板 + 系统盘序列号）；换电脑需重新签发。
- 激活方式：点顶栏「授权」查看本机机器码 → 联系作者获取授权码或 `license.dat` → 粘贴激活 / 放到 exe 同目录。
