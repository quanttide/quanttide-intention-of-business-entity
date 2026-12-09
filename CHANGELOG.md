# Changelog

## [Unreleased]

### Changed

- qtclass 按公测现状对齐：public 申请改交成品（按第 1 课交成品，成品即凭据）；招聘口径按「招聘不是业务」改写——index 整合节结论与同构条、growth 免费即投资两处、self-learning-platform「招聘和培训都是功能」；product 补「任务的库存与货架」分家；standardized-units 补首个落地例（试用任务结构化字段）

### Added

- qtclass/index.md：产教融合模式意图——实习与学习结合、整个模式围绕平台组织、关键在企业不断提供需求、双边市场收益（学费 + 众包提成）、主要难点是双方怎么信这个标准（学生信就业有用、企业信花小钱办大事）；由语境仓库 qtclass/intention 草稿（12-09）整理
- qtclass/market.md：市场意图——定价数量与深度两维、对团队大考（深度优先、数量补漏斗）、课堂社区启动做给基地看；nav 注册
- qtclass/production-internship.md：生产实习班意图——课堂招聘模式的入口 + 浙理工微专业教学任务双目标；流程往平台走（报名后学员要看到状态流转）、SITE/LITE 承载 2 到 4 周、对课堂产出量预期不高；源自生产实习群 12-07 ~ 12-09
- qtclass/vibe-coding.md：AI 编程班意图——软件生产流水线（WorkBuddy 开仓库 → 群讨论导入加工 → 流水线发布上线）、班委接 `qtgame-*` 仓库复现迭代并交接下一班委、创始人自 v0.3.0 起脱手、作品经 PR 回流主分支、改到学员能看懂为止；源自 AI编程群 12-08 ~ 12-09；toc 注册
- qtclass/index.md 增「我们自己是第一个企业实验」——自己是第一个企业客户，判据是离开创始人还能不能跑，两个现场为生产实习班与 AI 编程班

### Added
- intro/standardized-units.md：标准化交付单元意图——中央厨房与预制菜、按行业习惯装箱（课程/产品/配方/解决方案）、验收随单元走、公测反馈回流
- qtclass/learner-tiers.md：学员四等级分层（D/C/B/A）、优惠围绕在学/在反馈/在帮助、反馈机制平台化

### Changed
- 公测期验证口径从自我验证换市场验证：intro/index 转型主线、qtcloud 出发点、studio 末句、from-project-to-product 贝塔句四处同步
- 对照现状清理过时主张：双云阶段注、业务线两条改四条、根 index 咨询独立成行、curriculum 现状段改课程清单已立
- qtdata/product 新增「纠结已解：拆成数据配方」；qtdata/growth 补公测冷启动；qtconsult/index 从空壳补成入口页（解决方案标准化、从代笔到主张、市场验证）

### Removed
- `.github/workflows/deploy-oss.yml`（MyST Deploy to OSS）：停用——12-08 密钥轮换后本仓旧 AccessKey 报 403 InvalidAccessKeyId，其他子模块均无 OSS 工作流，先对齐只跑 `deploy.yml`；OSS 上线待新密钥再恢复
- qtclass/ 八个空篇（business、curriculum、growth、learner-tiers、market、product、public、self-learning-platform）：清空后删除，主题目录改按业务单元组织——只留 index 总纲 + production-internship + vibe-coding；toc 同步，「按业务单元组织」写入 AGENTS
- qtconsult/project/self.md（自我客户）：验证自己已不需要，公测期主场是市场验证；toc 同步，咨询独立成节
- qtclass/public.md：社会招生（C 端 / public）意图——三种业务模式并立、教学梯队从学员中生长（学生 → 学习委员 → 助教）、按投入方式分层管理、入口即筛选、以小班维持自持；由 context/qtclass/brochure/public.md 草稿 4-7 沉淀，注册进 `myst.yml` toc
- qtclass/product.md：产品定位（AI 原生的产教融合众包生态）、目标用户、三级火箭功能架构（site/lite/studio）、AI 原生创新点——CEO办公室 2026-11-13 讨论定稿，注册进 `myst.yml` toc
- 新增 intro/converge-to-tech-productivity.md：立旗（2026-11-02）——所有岗位收敛到技术的生产力水平，从内到外客户收敛向我们的水平；要什么/为什么两节，机制细节归洞察库

- qtclass/business.md：量潮课堂商业化意图——三条产品线（课程交付/教研/认证）、增长节奏与边界（不做什么）；叙事体，含定价转身的判断。三个付费端的对外口径归宣传册 qtclass/business.md，本篇只留内部判断
- index.md：仓库介绍页面（章节地图、从哪读起、本书边界、相关文献），站点首页

### Changed
- 加深三篇原文（2026-11-02）挂入收敛立旗：from-project-to-product 文末「收敛：答案的下一层」、from-heart-to-designer 结语前「从一个设计者到众多设计者」、intro/index 统一目标补立旗行；均互链 converge-to-tech-productivity

- qtclass/index.md：双云表述后补阶段性现状（仓内自持）与商业化篇章指向
- qtclass/growth.md：补付费与增长的分工——增长管获客、business.md 管变现
- intro/index.md 合并近期思考：新增「转型主线」「收敛」两节；业务线三处改写（课堂的客户是企业、招聘考核承担验真职能、咨询转为客户视角）；双引擎、产品与规则的分工、统一目标补入显性化
- README.md 减为仓库说明（内容导航移交 index.md）
- myst.yml 首项改为 index.md；补注册 qtconsult 的 product/studio.md 与 project/self.md

## [0.3.1] - 2026-09-29

### Added

- qtdata 三篇：量潮数据经营现状（index.md）、商务拓展（business.md）、客户画像（persona.md）
- qtclass、qtcloud 意图总述（index.md）
- 意图库维护规范（README、CONTRIBUTING、AGENTS）与工作意图上线部署工作流

### Changed

- 意图库按归属规则收敛：领域级意图下沉至对应领域意图库，公司层只保留编排级意图
- 精简 qtadmin 意图，更新 qtclass、intro 与 myst.yml 目录

### Removed

- qtcloud 各云意图（asset/execute/goal/innovate/meta/support/write）：下沉至对应领域意图库，归并为 qtcloud/index.md
- qtrecurit/index.md、qtadmin/asset.md、qtadmin/delib.md、qtadmin/strategy.md：下沉或归档
- qtconsult/index.md 的「目的、方法、问题」：迁出至教程仓库

## [0.3.0] - 2026-08-03

### Added

- 新增转型叙事《量潮业务版图》（intro/index.md）：业务线定位、双引擎、业务咬合与统一目标
- 新增量潮云统一目标：帮助人类消除人机协作摩擦的第二大脑（qtcloud-goal.md）
- 新增量潮课堂增长策略（qtclass/growth.md）：免费即投资、课堂替代招聘、三个飞轮

### Changed

- 转型叙事《从项目型公司到产品型公司》补充云转型路径、自我淘汰与冷启动增长机制、课堂人才供给、需求供应成本约束
- 转型叙事《从心脏到设计者》补充认知摩擦根本意义、复现即成熟机制、人才自给化维度（四维度扩为五维度）
- 量潮数据规模化愿景补充云转型路径与复现即成熟研发逻辑
- 量潮数据增长策略补充自我淘汰与冷启动机制
- 量潮课堂工作愿景补充课堂与招聘整合、商业模式修正（教学投资获得产出回报）
- 量潮创新管理意图补充云业务扩张（三类业务、双引擎）
- 管理后台愿景补充工作案例提炼链与培训 panel
- 更新 myst.yml 目录结构

## [0.2.6] - 2026-08-01

### Added

- 新增量潮招聘工作意图：序列（T0/T1/T2）与轨道（实习/实训、A/B 类）、筛选考核标准、经济账
- 新增元工程意图：工作意图作为元工程体系关键资产（AI 生成 + 人类整理的人机对齐）

### Changed

- qtadmin 愿景补充培养目标观察方法：从创始人与公司代表的交流话题看培养方向
- 更新 myst.yml 目录结构（新增量潮招聘章节、qtcloud-meta）

## [0.2.5] - 2026-08-01

### Added

- 补写转型叙事《从项目型公司到产品型公司》：项目型天花板、人治到法治的转型实质、从重到轻的转型路径、产品型公司形态

## [0.2.4] - 2026-08-01

### Added

- 新增量潮数据客户资产管理意图：客户资料进第二大脑为最高优先级
- 新增量潮创新管理意图：探索市场边界而非自研、创新管理档案、标准化向外
- 新增量潮写作云意图：分层元数据管理（library/book/article）、结构优先维护、教程体系分层、叙事目标 MVP

### Changed

- 更新量潮数据规模化愿景：补充平台观测视角（AI 做事人观测、项目容器、Project 级别）与事业部制组织保障
- 扩充数据工程标准意图：规格层/实现层分层、数据契约与数据蓝图、交付流程规范
- 补充执行云意图：跨平台迁移方法论与成熟度标准（版本号不等于能力）
- 补充创新管理意图：开源生态商业化策略（产品矩阵、模块替换、社区增长）
- 更新 myst.yml 目录结构

## [0.2.3] - 2026-08-01

### Added

- 新增量潮课堂自学平台愿景：课程云与学习云双云架构、蓝图机制、学生参与课程建设、团队层面教育服务

### Changed

- 更新量潮课堂工作愿景：三种服务模式改为三种内容形态，补充自学工具定位、双云架构与卖确定性商业模式
- 更新课程体系愿景：补充开源免费加付费服务模式、社区贡献与外部教程来源
- 标准课程愿景更名：strandard.md → curriculum.md（课程体系工作愿景）

## [0.2.2] - 2026-07-29

### Added

- 转型叙事：从项目型公司到产品型公司
- 转型叙事：让公司活过创始人——从心脏到设计者
- qtcloud 执行云工作意图：任务权责的第一公里
- qtcloud 支持云工作意图：无人值守的储电站模型
- qtdata 各领域意图：连接、数据运营、增长
- qtclass 产品意图：量潮课堂产品愿景

### Changed

- 重写 qtadmin 工作愿景：从平台方控制台到治理思想平台化
- 第二大脑文档移入 qtadmin 资产管理意图（second_brain.md → qtadmin/asset.md）
- 议事管理意图移入 qtadmin（delib/index.md → qtadmin/delib.md）
- 删除 qtcloud 整体愿景，拆分为执行云、支持云、资产云三朵云产品
- 更新 myst.yml 目录结构

## [0.2.1] - 2026-06-21

### Added

- qtcloud 愿景文档：量潮云工作愿景
- qtdata 愿景文档：量潮数据工作愿景
- qtadmin 愿景文档：量潮管理后台工作愿景

## [0.2.0] - 2026-05-11

### Added

- qtclass 愿景文档：量潮课堂工作愿景、标准课程工作愿景
- MyST 文档站点配置（myst.yml、GitHub Actions、GitHub Pages）

### Changed

- 调整标准课程愿景标题

### Removed

- 删除思考云临时文件

## [0.1.0] - 2026-05-05

### Added

- qtcloud-asset 愿景文档
- qtcloud 思考文档
- 初始化仓库
