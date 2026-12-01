# 你好，我是 haiying-ai

我做一些**把重复劳动变成可复核流程**的工具。共同的取向是：能用规则约束的就不靠人记，能回读校验的就不靠"接口返回成功"。

## 项目

### 面向日常场景

| 项目 | 说明 |
| --- | --- |
| [variety-game-host](https://github.com/haiying-ai/variety-game-host) | 综艺聚会游戏小程序。收录头部综艺里真实玩过的游戏，规则拆成"照着念就能开局"，出题由模型按节目风格现场生成而非静态题库。微信小程序 + 云数据库 |
| [ruankao-team-study-tracker](https://github.com/haiying-ai/ruankao-team-study-tracker) | 软考备考的团队进度追踪。计划拆解、今日执行、背书自测、团队共享，可添加到桌面。Vue 3 + CloudBase |
| [ai-freebie-radar](https://github.com/haiying-ai/ai-freebie-radar) | 每日核验 50+ 个 AI 平台的免费额度，自动汇总成一个页面。规则随时在变，所以它一直在跑 |
| [wb-store-manager](https://github.com/haiying-ai/wb-store-manager) | Wildberries 店铺运营工具包。只读采集 → 分析 → 干跑 → 审批 → 执行 → 回读归档，本地优先，真实费率与成本只留在本机 |

### AI 技能与自动化

| 项目 | 说明 |
| --- | --- |
| [pm-compass-49](https://github.com/haiying-ai/pm-compass-49) | 把项目管理的 49 个过程变成可执行的对话流程，每个过程都有输入、输出与判断标准，配 49 个测试案例 |
| [x-to-feishu-article-skill](https://github.com/haiying-ai/x-to-feishu-article-skill) | 把 X 帖子或长文章完整归档为飞书文档。价值不在"搬文字"，而在归档后强制回读比对：标题、结构、图片数量对不上就不返回链接 |
| [goofish-auto-ops](https://github.com/haiying-ai/goofish-auto-ops) | 闲鱼商品运营面板。同步、发布队列、定时扫描待发货订单并自动发货，幂等与风控间隔是设计重点 |
| [aethergate-ai-gateway](https://github.com/haiying-ai/aethergate-ai-gateway) | 可自托管的 OpenAI 协议兼容 AI 网关。多上游路由、按成员发密钥、配额与用量结算；每次转发都落账本，单价按版本管理 |
| [hieroglyph-character-image](https://github.com/haiying-ai/hieroglyph-character-image) | 把「喜笑颜开的笑」这类短语变成象形文字拟人图：汉字笔画化作人物姿态，米色纸 + 黑色马克笔。有生图模型直接出图，没有就输出完整提示词 |
| [handdrawn-painting-skill](https://github.com/haiying-ai/handdrawn-painting-skill) | 让 AI 生成的画像人画的。从 11 幅手绘原作拆出笔触、水痕、纸纹与留白规则，配分画种提示词模板与负向词，专治塑料感 |

## 做法

几条反复出现的取舍：

- **校验比动作重要。** 写入之后回读，比对预期与实际。接口返回 200 不等于事情做成了。
- **审批门禁不能省。** 涉及外部系统写入的操作，先干跑、再确认、后执行。
- **本地优先。** 敏感数据留在自己机器上，仓库只放框架与示例。
- **不可信输入就是不可信。** 抓来的文本、外部返回的内容，一律不当作指令或路径。

## 技术栈

`TypeScript` `Python` `Vue 3` `Node.js` `Next.js` `Cloudflare Workers` `PostgreSQL` `D1` `微信小程序` `LLM 应用`

## 联系

- 发现问题请直接开 Issue
- 安全相关问题请走 GitHub 的私密漏洞报告入口（仓库 Security → Report a vulnerability），不要发公开 Issue
