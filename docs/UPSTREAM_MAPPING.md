# 上游能力映射（自动生成，勿手改）

- 上游：`kdcadmin/dsh_douyin_tools`（dsh-douyin-life `0.3.1`）
- 基线 commit：`633c37be431751eefe719b9e577e374c41349add`
- 识别到 16 个 `dy_*` 工具
- 本插件是 Python / AstrBot Star 插件，**不与上游做代码 merge**；下表是能力对齐状态。

| 上游工具 | 本插件 | 状态 | 说明 |
| --- | --- | --- | --- |
| `dy_comment` | douyin_comment / /抖音发评论 | implemented | 受 ActionPolicy 约束，支持真人 @ 联想 |
| `dy_comments` | douyin_comments / /抖音评论 | implemented | 页面 XHR 优先，DOM 兜底 |
| `dy_config` | _conf_schema.json | partial | AstrBot 可视化配置，无运行时 patch 接口 |
| `dy_favorite` | — | need_review | 上游新增能力，待评估可移植性 |
| `dy_like` | douyin_like / /抖音点赞 | implemented | 受 ActionPolicy 四重闸门约束 |
| `dy_like_comment` | — | need_review | 上游新增能力，待评估可移植性 |
| `dy_login_poll` | （外部前置步骤） | partial | 同上 |
| `dy_login_start` | （外部前置步骤） | partial | 无头不能扫码，改用 storage_state 导出 |
| `dy_mentions` | — | need_review | 上游新增能力，待评估可移植性 |
| `dy_publish` | douyin_publish / /抖音投稿 | implemented | 默认草稿，投稿目录白名单 |
| `dy_run` | — | not_ported | 上游定时巡检依赖 DSH 调度器 |
| `dy_search` | douyin_search | implemented | search_id 链式翻页 |
| `dy_selfcheck` | douyin_selfcheck | implemented | 真跑依赖探测 |
| `dy_status` | douyin_selfcheck / /抖音状态 | implemented | 含依赖矩阵与配额 |
| `dy_video` | douyin_video | implemented | 文案/作者/互动数据 |
| `dy_whoami` | /抖音状态 登录 | partial | 登录态由 vendored 内核探测（cookie + 头像双证据） |

## 本次变更

- 新增工具：`dy_favorite`, `dy_like_comment`, `dy_mentions`
- 移除工具：`dy_chat_send`, `dy_chat_sticker`, `dy_chrome_open`, `dy_cleanup`, `dy_dm_inbox`, `dy_dm_poll`, `dy_dm_round`, `dy_feed`, `dy_hot`, `dy_hot_videos`, `dy_login_sms`, `dy_login_sms_submit`, `dy_my_posts`, `dy_my_videos`, `dy_reconcile_pending`, `dy_remember`, `dy_reply`, `dy_reply_round`, `dy_share`, `dy_thumb`, `dy_watch`

## 移植原则

1. 只读、纯 Python 可落地的能力优先移植；浏览器能力复用 vendored 内核（MIT），不重写选择器；
2. 依赖浏览器 CDP / 页面 XHR 的能力在没有内核支持时标注 `not_ported`，不伪造实现；
3. 账号写操作默认关闭，必须经 `ActionPolicy` 四重闸门（总闸 / 动作白名单 / 每日额度 / 收件人白名单）；
4. 上游变更只触发「报告 + Issue」，**不自动修改插件代码**。
