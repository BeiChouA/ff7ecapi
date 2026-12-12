# WorkBuddy 备注 · FF7EC 复活项目

Fork 日期：2026-12-12 ｜ 上游：shalzuth/ff7ecapi

## 为什么 fork
协议逆向技术底座（MIT）。IL2CPP metadata XOR 提取、MessagePack 掩码、REST-over-TCP、资源抓取的奠基实现。

## 用途
- 还原 MasterData 字段名：`Command.DB.*`
- 认证状态机（PostAuthGameRegister → Session → UserTitle → TutorialSkip）
- `Utils/Crypto.cs` 的 clientApiKey/serverApiKey（GameSave 解密尝试已用）

⚠️ 最后提交 2023-12-06，是教学仓库不是服务端。我方已本地克隆于 `GameLab/Revival/FF7EC/community/ff7ecapi/`。本地解密已全部完成，此 fork 主要作字段/协议参考与版本留档。