# EPLAN 工作台 · 发布页（仅软件成品，不含源码）

> 柜内布局 · 导轨线槽 · 接线 · 电气原理图 · **PLC 梯形图（电气图 → 西门子 S7 I/Q 梯形图 / SCL / I/O 表）** · 通电仿真 · 三维预览 · 生成 EPLAN 原生工程（.elk）
> 作者：Julian · wangjunlin0824@163.com · Copyright © 2026 Julian. All rights reserved.

**本仓库只发布打包好的软件成品与更新清单（GitHub Releases + 根目录 update.json），不存放源代码。**

## 下载最新版本

| 文件 | 说明 |
| --- | --- |
| `EPLAN-Workbench.exe` | 桌面软件版单文件（Windows 10/11 x64，已内置 .NET 与页面；下载后改名为 `EPLAN工作台.exe`，放进程序目录即可；首次使用请搭配下方便携版压缩包里的 `WebView2Runtime` 文件夹，或系统已安装 WebView2 Runtime） |
| `EPLAN-Workbench_v1.12.0_portable.zip` | 便携版压缩包（解压得到 `EPLAN工作台_v1.12.0` 文件夹：exe + 内置 WebView2 运行时 + 使用说明 + 升级说明），发给新用户用这个；**不含 license.dat** |
| `update.json` | 在线更新清单（ECDSA P-256 签名；软件自动读取，无需手动下载） |

## 升级方式

- **v1.11.2 及以上**：打开软件 →「⚙ 设置 → 关于 → 软件更新」点「检查更新」→「下载并安装更新」→「立即重启并更新」。下载使用多源加速（多个镜像分片并行 + 官方源兜底，47.5 MB 约 2 分钟），程序自动替换并重启，项目、设置、自定义器件库与授权全部保留。
- **v1.10.0 / v1.11.0 升级到 v1.11.2（需要手动下载一次）**：这两个版本的更新器只有 GitHub 直连，国内下载很慢（约 3–13 KB/s），请用下面的镜像链接手动下载新版，以后就能用加速一键升级：
  - 便携版：`https://gh-proxy.com/https://github.com/Jwang0824/eplan-workbench/releases/download/v1.12.0/EPLAN-Workbench_v1.12.0_portable.zip`（约 372 MB，解压后把旧目录的 `license.dat` 放到新 `EPLAN工作台.exe` 同级）
  - 只换 exe：`https://gh-proxy.com/https://github.com/Jwang0824/eplan-workbench/releases/download/v1.12.0/EPLAN-Workbench.exe`（改名为 `EPLAN工作台.exe` 覆盖旧 exe）
  - 备用镜像前缀：`gh-proxy.org`、`ghfile.geekertao.top`、`ghproxy.imciel.com`（把 `gh-proxy.com/` 换掉即可）
- **v1.9.0 及更早**：没有自动更新。关闭旧软件 → 备份旧目录 `license.dat` → 解压新版便携版 zip 到新文件夹 → 把 `license.dat` 复制到新 `EPLAN工作台.exe` 同级 → 双击新版 exe。授权绑定机器码，同一台电脑继续有效，无需重新申请。
- 自动更新只替换程序 exe；`WebView2Runtime` 文件夹、`license.dat` 不会被改动。

## 更新源（程序内置，自动依次尝试）

1. `https://raw.githubusercontent.com/Jwang0824/eplan-workbench/main/update.json`
2. `https://github.com/Jwang0824/eplan-workbench/releases/latest/download/update.json`
3. `https://api.github.com/repos/Jwang0824/eplan-workbench/releases/latest` → 资产 `update.json`

安装包下载：v1.11.2 起并行探测多个 GitHub Releases 加速镜像（gh-proxy.com / gh-proxy.org / ghfile.geekertao.top / ghproxy.imciel.com / ghfast.top / ghproxy.net / mirror.ghproxy.com / gh.llkk.cc）与官方直链 / API 资产地址，按实测速度分配并发、256 KB 分片并行下载。清单与安装包全程受 ECDSA P-256 签名与 SHA-256 校验保护：任何线路下载的数据最后都要通过清单里签名的 SHA-256 与文件大小核对，不符即删除并拒绝安装。

## 当前版本更新说明

- 新增「梯形图」视图（西门子 S7 I/Q 风格）：由电气图纸的触点 / 线圈接线自动转换——串联合并 = 与、并联合并 = 或、常闭取反；自动识别自锁（输出自身常开辅助触点并接启动条件）、互锁（对方常闭辅助触点串入本回路）、按钮 / 热继 / 传感器 → DI、线圈 → DO、时间继电器 → TON 定时器。样例一次生成 3 个梯级（正转自锁互锁 / 反转自锁互锁 / KT1 延时投入）。
- 新增「三相电机正反转（电气图 → 梯形图转换）」样例：12 个器件 / 25 根导线 24VDC 控制回路（SB0 停止常闭、SB1/SB2 启动常开、FR1 热继常闭、KM1/KM2 正反转接触器带辅助触点、KT1 时间继电器、KM3 延时接触器、HL1/HL2 指示灯）；顶部「载入样例」可在旧 S7-1500 控制柜样例与它之间选择。
- 梯形图图页（A3）：梯级触点 / 并联合并分支 / 线圈 / TON 框 + 逻辑式与输出标注 + 图例；第二页「I/O 地址表与改造接线」+ 转换规则 + 待确认清单；左侧竖排目录点梯级跳转、缩放 / 适合宽度 / 导出 SVG，导出的 EPLAN 工程自动追加梯形图图页。
- 输出两种格式：① 图纸（梯形图 SVG 可打印 / EPLAN 工程图页）；② 程序文本（西门子 S7 SCL .scl，TIA Portal 外部源参考；PLC I/O 表 CSV，含 DI / DO / TON 与改造接线建议）。「映射与整定」可手工改 I/Q 地址与定时器 PT（校验格式 / 重复，保存在项目里随项目文件走）。
- 接触器库补齐辅助触点：所有接触器新增 13–14 常开、21–22 常闭引脚与引脚说明（自锁 / 互锁用）。
- 转换电平约定：外部输入触点按 PLC 实际电平（1 = 现场触点导通），常闭按钮 / 热继保持常闭接入 DI（常态 1）、程序中按常开触点直接使用 %I；桥式 / 环形网络按简单路径近似并列入待确认，不静默猜测。

## 历史版本

见本仓库 [Releases](../../releases) 页面（每个版本都附带签名过的 `update.json` 与 `EPLAN-Workbench.exe`）。

## 授权

- 软件为授权制：未激活可浏览与编辑，保存 / 导出 / 生成 EPLAN 工程前会提示激活。
- 授权与电脑机器码绑定（CPU + 主板 + 系统盘序列号）；换电脑需重新签发。
- 激活方式：点顶栏「授权」查看本机机器码 → 联系作者获取授权码或 `license.dat` → 粘贴激活 / 放到 exe 同目录。
