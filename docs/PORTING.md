# 移植计划（P1 起）

基线：`dsh-educoder` 1.1.0（MIT，见 `LICENSE.dsh-educoder`）。
能力来源：`educoder-auto-solver`（MIT）。详细调研见 cloudnotes 项目笔记 `项目/头歌/三项目调研与整合计划.md`。

## 模块映射

| 目标模块 | 来源 | 改造点 |
|---|---|---|
| `lib/answer-source.js` | auto-solver `solver/answer-source.js` | 注入 dsh 的 client；模板缓存落本机文件 |
| `lib/oss.js` | auto-solver `platform/oss.js` | `gmRequest` → `fetch`；保留 STS 解密与 OSS 签名 |
| `lib/strategies/common-homework.js` | auto-solver 同名策略 | 模型调用改 `askModel`；去掉编造过程的提示词 |
| `lib/strategies/linux-env.js` + `lib/ssh.js` | auto-solver `linux-env.js`、`ssh/*` | 传输改 Host；SSH 复用 `cf-ssh-exec` 或引入 `ssh2` |
| `lib/classifier.js` / `lib/evaluator.js` | auto-solver 同名模块 | 直接移植并补测试 |
| `lib/materials.js` | 新写 | 课程资料接口待真实账号只读探测 |

## 验收顺序

1. 离线测试（mock 平台）覆盖新报文形状。
2. 真实账号只读巡检（`mode=survey` / `scan`）。
3. 单题真实提交验证（显式触发，消耗评测次数）。

## 安全约定

- 默认只读；真实提交必须显式 `solve`。
- 密码与会话只落本机；不写入仓库与对话。
- 缺资料时如实报告，不编造实验过程。
