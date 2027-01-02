# 公主连结助手 · 更新下载页

《公主连结 Re:Dive》台服桌面助手的官方更新页，用于发布可执行更新包与版本清单，**不包含任何源代码**。

## 当前最新版本：`v1.3.0`（2027-01-02）

新增战绩复盘和门票刷完，修正战斗预测、选人与装备估算。

- 新增「战绩复盘」页面：可查看历史战绩、任务记录、战斗统计和分数线分布，并支持导出、导入和重置记录。
- 新增「将门票刷完」选项：勾选后会连续使用手头门票开局，直到门票用完。
- 修正战斗胜率虚高或偏低的问题：模拟种子没跑满时不再按满额显示，普通关也会把暗影关等高威胁关卡纳入判断。
- 修正多队打首领时后续队伍会把已倒小怪重新打一遍，以及召唤物可能让已倒小怪“复活”的问题，连续作战预测更贴近实战。
- 修正战败后直接撤退的问题：现在战败会先判断还能不能打，能打就换队重试，不再直接撤退。
- 修正选人偏向试用角色的问题：分数接近时优先自己的 SP 角色，其次自己的角色，最后才是试用角色；并修复个别情况下选人计算报错。
- 修正装备和大师技能的估算方式，让预测更贴近账号实际练度，五星装备也会按队伍合理分配。
- 修复「打完这一把结束」按钮在较窄窗口下显示不完整的问题。
- 战绩复盘按结算设置分组展示，切换不同分数线查看更直观。
- 更新后账号、缓存和日志会保留，不需要重新导入数据；旧的 v1.1.1 等版本仍按整套包方式升级。
- 预测更贴近台服实战后，同一队伍的胜率可能比以前略高或略低，这是校正后的正常变化。

## 旧版 v1.1.1 等旧版升级方法

旧版在线更新器会提示「更新包修改了台服绑定元数据」而拒绝自动更新，这是正常保护，请手动整套包升级：

1. 先完全关闭正在运行的「公主连结助手」窗口。
2. 下载整套包：`https://github.com/xiaoxiangzima/pcr-arena-helper-updates/releases/download/v1.3.0/pcr-arena-helper-v1.3.0-whole-package-win-x64.zip`
3. 把压缩包里的全部文件解压到旧版助手文件夹，覆盖同名文件；不要删除 `cache`、`data` 文件夹。
4. 双击文件夹里的 `apply_update.bat`，等待提示「更新完成！」。
5. 打开 `公主连结助手.exe`，右上角应显示 v1.3.0。

- **整套包大小**：`258111860` 字节
- **整套包 SHA256**：`39F1832DE216FEDCBE557A9C1179C1F7846EED0C07701126391BF9058282AC37`

## 下载与校验

- **主更新清单（Releases，无 raw 缓存延迟）**：`https://github.com/xiaoxiangzima/pcr-arena-helper-updates/releases/latest/download/latest.json`
- **备用更新清单（raw）**：`https://raw.githubusercontent.com/xiaoxiangzima/pcr-arena-helper-updates/main/latest.json`
- **完整更新包**：`https://github.com/xiaoxiangzima/pcr-arena-helper-updates/releases/download/v1.3.0/pcr-arena-helper-v1.3.0-win-x64.zip`
- **完整包大小**：`168955081` 字节
- **完整包 SHA256**：`CEC81B3F556EDC026AFE3AF57ECC2638ABC370AA98DCFE128FEB286306D248BE`
- **增量包（v1.2.0 → v1.3.0）**：`16962189` 字节，SHA256 `245072710ACC7974B6E9223394DB5644EE735705BCE5700EEA4E9C847BDCEC2A`
- **增量包（v1.1.1 → v1.3.0）**：`16963598` 字节，SHA256 `A7000DE21E35BE9D43243460BB0BC1A230EE99F403878A3B0BEA6F98539D3006`
- **增量包（v1.1.0 → v1.3.0）**：`16963551` 字节，SHA256 `F658369A27C5D74195BA7DD04FAC32AAFF672B73292A79D9EA10A419173C2327`
- **配套模拟器 DLL SHA256**：`4BD12BE83E78C0DE2DB48261A260AF01F30297AA0007D0C1FD8EDE699DE24A90`
- **模拟器独立更新清单**：`https://github.com/xiaoxiangzima/pcr-arena-helper-updates/releases/download/sim-assets/sim_latest.json`
