# DeepSeek Harness (DSH) 插件与技能

让 agent 少踩坑、会协作、能发布。

**安装（经验卡插件）**
- CLI：dsh plugin --profile web add dsh-procedures
- 或 DSH 桌面 → 插件管理里搜 dsh-procedures

## 经验卡（最常用）

**dsh-procedures** — 踩过的坑变成卡片，报错时只注入一行提示，命中后再读那张卡；卡不常驻上下文。单次命中实测省约 86.5% token。

- 仓库与 30 秒安装：https://github.com/fubai-fenzhi/dsh-procedures
- 社区卡库（38 张，可 pull / 可投稿）：https://github.com/fubai-fenzhi/dsh-procedures-community
- AI 速查：https://github.com/fubai-fenzhi/dsh-procedures/blob/main/AI-GUIDE.md
- npm：`dsh-procedures`

## 更多插件

| 插件 | 一句话 |
| --- | --- |
| [dsh-team-room](https://github.com/fubai-fenzhi/dsh-team-room) | 团队协作室：聊天 / 任务 / 发布请求 / 成员 / 归属，挂在 DSH webServer 上 |
| [dsh-publish-helper](https://github.com/fubai-fenzhi/dsh-publish-helper) | 发布助手：上架预检、生成 registry entry、提 PR、发布与撤回 |
| [dsh-capability-index](https://github.com/fubai-fenzhi/dsh-capability-index) | 能力索引：按套件查清已装插件有哪些工具和技能 |
| [dsh-gate](https://github.com/fubai-fenzhi/dsh-gate) | 确定性门禁：gates.json 配置 → PASS/FAIL + 失败码；随包 grill-me / gate 技能 |
| [dsh-qqmail](https://github.com/fubai-fenzhi/dsh-qqmail) | 多邮箱（QQ / 139 等）统一摘要、归档与发送 |
| [dsh-session-admin](https://github.com/fubai-fenzhi/dsh-session-admin) | 会话管理：rename / archive / pin / sweep，带审计与回滚 |
| [dsh-bilibili-upload](https://github.com/fubai-fenzhi/dsh-bilibili-upload) | 在对话里上传与编辑 B 站视频（标题、封面、分区、可见性） |

## 技能

- `platform-publish`：多平台上架 SOP（POSIX zip、字段硬限、敏感词、回执与回读）
- `write-procedure-card`：按规范写一张经验卡并过 audit
- `verify-dsh-procedures`：检查经验卡插件钩子 / CLI / inbox 是否完好

## 链接

- npm：`dsh-procedures` · `dsh-team-room` · `dsh-publish-helper` · `@fubai-fenzhi/dsh-gate` · `@fubai-fenzhi/dsh-qqmail` · `@fubai-fenzhi/dsh-session-admin`
- 插件精选目录：https://github.com/fubai-fenzhi/awesome-dsh-plugin
