# 公主连结助手 · 更新下载页

《公主连结 Re:Dive》台服桌面助手的官方更新页，用于发布可执行更新包与版本清单，**不包含任何源代码**。

## 当前最新版本：`v1.2.0`（2027-01-01）

合并新版模拟引擎并修正估算口径，让战斗预测更贴近台服实战。

- 修复老虎机「再较量一次」收手后弹出「无法获得奖励」被误判为无票并自动停止的问题，点掉提示后继续。
- 修复首领战失败后画面偶尔被当成等待中、卡住后停止的问题，失败后正常继续换队或撤退流程。
- 修正模拟时大师技能和特别装备的估算方式，避免预测伤害和胜率虚高。
- 固定使用台服已验证的数据和配套引擎，更新后不会混入残缺数据。
- 此版本需要整套包更新（旧版请按下方「旧版升级方法」手动升级）；账号、缓存和日志会保留。
- 模拟改用更保守的估算口径，同一队伍的预测伤害和胜率可能比旧版低，这是校正后的正常结果。

## 旧版 v1.1.1 等旧版升级方法

旧版在线更新器会提示「更新包修改了台服绑定元数据」而拒绝自动更新，这是正常保护，请手动整套包升级：

1. 先完全关闭正在运行的「公主连结助手」窗口。
2. 下载整套包：`https://github.com/xiaoxiangzima/pcr-arena-helper-updates/releases/download/v1.2.0/pcr-arena-helper-v1.2.0-whole-package-win-x64.zip`
3. 把压缩包里的全部文件解压到旧版助手文件夹，覆盖同名文件；不要删除 `cache`、`data` 文件夹。
4. 双击文件夹里的 `apply_update.bat`，等待提示「更新完成！」。
5. 打开 `公主连结助手.exe`，右上角应显示 v1.2.0。

- **整套包大小**：`258056584` 字节
- **整套包 SHA256**：`C04EFB9E2EAEAE8CA0F70A26C8C298B40C137769ABFFE389EE7CBD22558A5285`

## 下载与校验

- **主更新清单（Releases，无 raw 缓存延迟）**：`https://github.com/xiaoxiangzima/pcr-arena-helper-updates/releases/latest/download/latest.json`
- **备用更新清单（raw）**：`https://raw.githubusercontent.com/xiaoxiangzima/pcr-arena-helper-updates/main/latest.json`
- **完整更新包**：`https://github.com/xiaoxiangzima/pcr-arena-helper-updates/releases/download/v1.2.0/pcr-arena-helper-v1.2.0-win-x64.zip`
- **完整包大小**：`168899805` 字节
- **完整包 SHA256**：`511A2FB60FEE3AB4A88E28D2DA47CB63971297C504790CE53BCD0AE58B4AFE60`
- **增量包（v1.1.1 → v1.2.0）**：`16840209` 字节，SHA256 `88A1C627F371BD2D153CBA0E549EB20D65025673EC6AA2AEE106DF58C681C7D1`
- **增量包（v1.1.0 → v1.2.0）**：`16908279` 字节，SHA256 `2C355502DBFA14BEF4A57948A5A16E17FAA0DFFBAB7439DACB91AA078EFB2CF9`
- **增量包（v1.0.8 → v1.2.0）**：`16908282` 字节，SHA256 `7283F7CC1A7D359551A406367C21CD25FA3E946729913BE7D0F760CB7DF7681B`
- **配套模拟器 DLL SHA256**：`4BD12BE83E78C0DE2DB48261A260AF01F30297AA0007D0C1FD8EDE699DE24A90`
- **模拟器独立更新清单**：`https://github.com/xiaoxiangzima/pcr-arena-helper-updates/releases/download/sim-assets/sim_latest.json`
