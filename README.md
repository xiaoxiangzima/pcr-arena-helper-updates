# 公主连结助手 · 更新下载页

《公主连结 Re:Dive》台服桌面助手的官方更新页，用于发布可执行更新包与版本清单，**不包含任何源代码**。

## 当前最新版本：`v1.1.1`（2027-01-01）

修复台服模拟器误读不完整数据库导致迷宫遗物识别异常的问题。

- 台服模拟器固定使用已验证的数据库与模拟引擎，不再误读不完整的更新文件，迷宫遗物恢复正常识别。
- 程序更新失败会自动恢复旧版本并重新打开；需要整套包更新时会明确提示，避免单独更新主程序后无法启动。
- 启动时会继续检查本项目更新仓库，有新版本仅提示、不自动下载；不会连接官方上游，也不会改动账号、练度、缓存和模拟器目录。
- 竞技场与碎片规划模块保持原逻辑，不受本次调整影响。

## 下载与校验

- **主更新清单（Releases，无 raw 缓存延迟）**：`https://github.com/xiaoxiangzima/pcr-arena-helper-updates/releases/latest/download/latest.json`
- **备用更新清单（raw）**：`https://raw.githubusercontent.com/xiaoxiangzima/pcr-arena-helper-updates/main/latest.json`
- **完整更新包**：`https://github.com/xiaoxiangzima/pcr-arena-helper-updates/releases/download/v1.1.1/pcr-arena-helper-v1.1.1-win-x64.zip`
- **完整包大小**：`168898828` 字节
- **完整包 SHA256**：`E1E337C017DA2C7655B465A5A0EFC62EB3D9339FFE7FE11634A58FEF9716667D`
- **增量包（v1.1.0 → v1.1.1）**：`16899681` 字节，SHA256 `816735C15987372A3AB9B4C8EF77A024C04D5CA3AA071A262A8E870F2AC3BDE8`
- **增量包（v1.0.8 → v1.1.1）**：`16899687` 字节，SHA256 `BE0AD21BD6B02E5E58483E0DF5F4A73303AF70B694E7B47333266E0AF19324B8`
- **增量包（v1.0.7 → v1.1.1）**：`16899683` 字节，SHA256 `2777538FC5B6FD0DCB6EE3CD7FB657EB89885314EADF1C05E50EE5711C041605`
- **配套模拟器 DLL SHA256**：`83F6A43B3C45EF99A1C536A679AE644F20AEFF8886E27079B39C2B0B29EC45EA`
- **模拟器独立更新清单**：`https://github.com/xiaoxiangzima/pcr-arena-helper-updates/releases/download/sim-assets/sim_latest.json`
