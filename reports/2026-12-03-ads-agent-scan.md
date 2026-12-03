# 2026-12-03｜广告投放 Agent / AI 项目日报

本期推荐 **7 个**有明确投放用途、且 GitHub Stars ≥100 的项目。做 Google Ads 账户诊断，优先看官方 Google Ads MCP；做跨平台效果周报与预算变更审批，优先看 LangChain Paid Media Agent；做广告素材变体，优先看 AdCraft。

## 今日变化

在本期复核的 7 个入选仓库中，未发现默认分支提交或 README 改动；不把热度增加当成功能发布。相对上次采样，AdCraft 增加 19 Stars（本组最大增量），Claude Ads 增加 15，Ryze 广告接入文档增加 13。高星的 Ryze 泛营销技能合集同时覆盖 SEO 等领域，不纳入，也不与专门的广告接入指南合并计算热度。

## GitHub 项目对比

12 月 3 日采样（UTC：`2026-12-03T00:56:16.156Z` 至 `2026-12-03T00:56:19.151Z`）。括号是相对 12 月 2 日实际采样的变化，不假定正好 24 小时。Stars / Forks 表示仓库关注度，不代表付费用户、实际采用或投放效果。能力来自固定提交的第一方 README，未连接真实广告账户。

| 项目 | Stars | Forks | 投放用途及边界 | 第一方证据 |
| --- | ---: | ---: | --- | --- |
| AgriciDaniel/claude-ads | 11500 (+15) | 1650 (+4) | 投放审计、预算节奏测算、优化和上线草案；适合先诊断再生成变更计划。默认只读；实盘变更涉及启用能力和审批检查，不等于所有平台支持写入。 | [84 行](https://github.com/AgriciDaniel/claude-ads/blob/660b53340df3a0fb58347d3b4ea5bd4feff3145b/README.md#L84)、[88 行](https://github.com/AgriciDaniel/claude-ads/blob/660b53340df3a0fb58347d3b4ea5bd4feff3145b/README.md#L88)、[104 行](https://github.com/AgriciDaniel/claude-ads/blob/660b53340df3a0fb58347d3b4ea5bd4feff3145b/README.md#L104)、[275 行](https://github.com/AgriciDaniel/claude-ads/blob/660b53340df3a0fb58347d3b4ea5bd4feff3145b/README.md#L275) |
| irinabuht12-oss/google-ads-meta-ads-mcp | 8412 (+13) | 371 (+0) | Ryze 托管连接器接入指南，面向 Google / Meta 广告分析与管理，文档称写入需审批。适合评估快速接入；Stars 属于文档仓库，不能据此判断服务采用率或自托管能力。 | [15 行](https://github.com/irinabuht12-oss/google-ads-meta-ads-mcp/blob/a4911a848c5c698484f6d02b84e1585010895a44/README.md#L15)、[21 行](https://github.com/irinabuht12-oss/google-ads-meta-ads-mcp/blob/a4911a848c5c698484f6d02b84e1585010895a44/README.md#L21)、[23 行](https://github.com/irinabuht12-oss/google-ads-meta-ads-mcp/blob/a4911a848c5c698484f6d02b84e1585010895a44/README.md#L23)、[56 行](https://github.com/irinabuht12-oss/google-ads-meta-ads-mcp/blob/a4911a848c5c698484f6d02b84e1585010895a44/README.md#L56) |
| pipeboard-co/meta-ads-mcp | 1397 (+3) | 288 (+0) | Meta 系列、广告组、素材、预算和定向，适合从效果分析进入受控调整。文档区分托管与自托管，托管多平台能力不等于这个仓库的本地功能。 | [43 行](https://github.com/pipeboard-co/meta-ads-mcp/blob/5ba9b7da21aca61392d546f3b3d59ef05ea021a1/README.md#L43)、[85 行](https://github.com/pipeboard-co/meta-ads-mcp/blob/5ba9b7da21aca61392d546f3b3d59ef05ea021a1/README.md#L85)、[179 行](https://github.com/pipeboard-co/meta-ads-mcp/blob/5ba9b7da21aca61392d546f3b3d59ef05ea021a1/README.md#L179) |
| googleads/google-ads-mcp | 1260 (+1) | 398 (+3) | Google 官方 MCP，适合读取系列效果与查询字段元数据。其文档列出的写入限于素材、视频上传和标签等，走提议与确认；不是通用系列管理或竞价引擎。 | [165 行](https://github.com/googleads/google-ads-mcp/blob/c4fd32e9b9dbfce0a4a119c43be3a72704fddb36/README.md#L165)、[168 行](https://github.com/googleads/google-ads-mcp/blob/c4fd32e9b9dbfce0a4a119c43be3a72704fddb36/README.md#L168)、[170 行](https://github.com/googleads/google-ads-mcp/blob/c4fd32e9b9dbfce0a4a119c43be3a72704fddb36/README.md#L170)、[187 行](https://github.com/googleads/google-ads-mcp/blob/c4fd32e9b9dbfce0a4a119c43be3a72704fddb36/README.md#L187)、[378 行](https://github.com/googleads/google-ads-mcp/blob/c4fd32e9b9dbfce0a4a119c43be3a72704fddb36/README.md#L378) |
| GML-MMGroup/AdCraft | 984 (+19) | 114 (+0) | 多 Agent 广告视频制作，支持按镜头编辑并复用版本化素材。适合做同一卖点的素材变体；未验证广告账户管理或上线能力。 | [74 行](https://github.com/GML-MMGroup/AdCraft/blob/9a7b584b79894d7f293021adb2669a1842b5db66/README.md#L74)、[94 行](https://github.com/GML-MMGroup/AdCraft/blob/9a7b584b79894d7f293021adb2669a1842b5db66/README.md#L94)、[100 行](https://github.com/GML-MMGroup/AdCraft/blob/9a7b584b79894d7f293021adb2669a1842b5db66/README.md#L100)、[118 行](https://github.com/GML-MMGroup/AdCraft/blob/9a7b584b79894d7f293021adb2669a1842b5db66/README.md#L118) |
| kLOsk/adloop | 306 (+2) | 76 (+0) | 结合 Google Ads 与 GA4 找出付费流量高但低转化的落地页，支持系列表现诊断。Google Ads 写入文档采用草案、预览、确认；不把同样写入能力推广到其他平台。 | [63 行](https://github.com/kLOsk/adloop/blob/5cfe37bd9287f1429d849a953aa4368098045d5d/README.md#L63)、[101 行](https://github.com/kLOsk/adloop/blob/5cfe37bd9287f1429d849a953aa4368098045d5d/README.md#L101)、[297 行](https://github.com/kLOsk/adloop/blob/5cfe37bd9287f1429d849a953aa4368098045d5d/README.md#L297)、[299 行](https://github.com/kLOsk/adloop/blob/5cfe37bd9287f1429d849a953aa4368098045d5d/README.md#L299) |
| langchain-ai/paid-media-agent | 144 (+1) | 31 (+0) | 跨平台对比花费、转化、ROAS 和预算节奏并生成报告或预算/状态提案。适合周报和人工审批流程参考；文档中的审批机制未经实盘验证。 | [35 行](https://github.com/langchain-ai/paid-media-agent/blob/a599253255cd9ddf9141f00c41a2493764f77004/README.md#L35)、[97 行](https://github.com/langchain-ai/paid-media-agent/blob/a599253255cd9ddf9141f00c41a2493764f77004/README.md#L97)、[104 行](https://github.com/langchain-ai/paid-media-agent/blob/a599253255cd9ddf9141f00c41a2493764f77004/README.md#L104)、[130 行](https://github.com/langchain-ai/paid-media-agent/blob/a599253255cd9ddf9141f00c41a2493764f77004/README.md#L130) |

## 平台产品观察（不与 GitHub 混排）

- [Amazon Ads Agent](https://advertising.amazon.com/library/news/amazon-ads-agent)：Amazon 9 月 29 日公告介绍了覆盖 Sponsored Ads、全漏斗及展示/视频/音频的对话式投放能力。适合参考平台内从洞察到执行的流程。公告所述能力分阶段推出，未验证各账户可用范围；未取得可比较的活跃广告主数据，不纳入热度排名。
- [Google Ads Advisor](https://blog.google/products/ads-commerce/ads-advisor-google-ads/)：Google 官方介绍其提供效果洞察、素材创意和账户行动建议，并称执行前请求用户批准。适合参考平台内的人机审批交互；未取得可比较的采用量。

## 筛选范围

GitHub REST 搜索覆盖 Google、Meta、TikTok、Amazon、MCP、付费媒体、素材、竞价、衡量等 10 组关键词，每组按 Stars 取前 25 条，共 223 个去重线索。结合历史观察名单抽样复核 8 个候选 README；这不是对全部线索的逐一审查，也不声称覆盖全网。平台观察另查第一方公告。排除泛营销技能集、通用素材工具和不以广告投放为主营用途的仓库；Meridian 本期不纳入 Agent 推荐表，README 侧重营销组合建模。快照保存采样时间、来源、行号和内容哈希，不复制第三方 README 全文。
