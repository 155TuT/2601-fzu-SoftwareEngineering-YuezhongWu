# PebblePile Android 0.1.0 冲刺计划

| 项目 | 内容 |
| --- | --- |
| 这个作业属于哪个课程 | [福州大学 2026 秋软件工程](https://edu.cnblogs.com/campus/fzu/202601SofwareEngineering) |
| 这个作业要求在哪里 | [第三次团队作业 · Alpha 冲刺](https://edu.cnblogs.com/campus/fzu/202601SofwareEngineering/homework/16792) |
| 团队名称 | 你所热爱的就是软件工程 |
| 团队成员-学号 | 王智壹-052403137、郑嘉文-052402132、林叶鑫-182400320、张洋-072408137、陈飞扬-102402118、周恪玄-022403140、李宗欣-102401507、陈柏睿-072408101、马晨曦-102401504、林金晶-102401505、陈柯男-072308130 |
| 这个作业的目标 | 在 Android 手机上跑通记录、找回、建议、反馈和纠正，从团队仓库发布可直接安装的 PebblePile `v0.1.0`。 |

## 这次要做出什么

做菜谱助手时，我们遇到过一个问题。直接问大模型就能得到一道菜谱，用户为什么还会打开我们的应用？回头看，值得留下的是吃完这顿饭的感受，以及它怎样影响下一次选择。同一个人加班后想少洗几个碗，周末却愿意慢慢做饭。叠石要记得这两种情况，还要能让本人看见依据、改正我们的理解。饮食是这次跑通产品的第一个场景。[选题反思](https://github.com/155TuT/PebblePile/blob/main/docs/recipe/reply.md) · [项目改向与需求](https://github.com/155TuT/PebblePile/blob/main/docs/prd.md)

本轮从团队仓库的 `033eb39` 开始。我们已经有系统和数据库设计、视觉规范、20 个移动端页面状态和 125 个导览动作。上次用示例数据走查了页面，这次要建起 Android 工程，让前端、存储和算法拿同一份晚餐材料联调，在真机上看一条原话怎样保存、怎样影响下一次建议。[仓库基线](https://github.com/155TuT/PebblePile/tree/033eb39b1a1462efb89df41aa00911831ae9e1f9) · [原型与验证记录](https://github.com/155TuT/PebblePile/blob/main/docs/prototype-design.md)

**`0.1.0` 只交付 Android APK。** 一位新用户装好后，可以走完下面这条流程。

1. 在首页记一条实际经历，或从 Android 分享菜单送入一段文字，确认保存。退出重开，能按时间和标签在记录库找到同一条原话。
2. 分两次记下加班晚餐，再问“今天加班，预算二十元，晚饭吃什么？”叠石从饮食场景的候选里给出建议。点开“依据”，能看到用到哪两次经历、原话在哪里。换成周末条件，再看候选如何变化。
3. 把“最后吃了热汤面，省时也省事”补到原事项。用户可以排除一个打错的标签，也可以把“加班时优先省事”改成“只在工作日加班时优先省事”。保存后再次提问，按新条件取依据。

首版支持单人、本机、文字输入，随包提供可离线使用的饮食规则和候选。空库可以直接记自己的内容。图片识别、完整备份恢复、外部 Agent 接口和其他客户端排入后续版本。

## 按模块发任务

每个模块对应一张 Issue，负责人评估选型、交付模块，并跟进到下游验收。下表按本次软件交付估算工作量。[v0.1.0 里程碑](https://github.com/155TuT/PebblePile/milestone/1)

| 模块任务 | 负责人（GitHub） | 要交付什么，交给谁 | 预计工作量占比 |
| --- | --- | --- | ---: |
| 模块派单、接口对接与发布验收 | 王智壹 `155TuT` | 建里程碑、分派模块、协调接口，核对晚餐流程与签名包后确认发布。备份当前 `main`，在 Beta 冲刺中自己负责重构，把可用的 Android 包交林金晶。 | 5% |
| 竞品实测与目标用户试用 | 林金晶 `StarrLin7` | 给林叶鑫晚餐验收脚本，整理竞品操作记录和目标用户访谈材料。拿到王智壹交付的 Beta 包后，邀请参与者重做原任务，回传完成情况和问题。 | 10% |
| Android 组件与视觉验收 | 马晨曦 `Machenxii` | 复用浅砂与苔绿配色、Iconoir 图标，交付两位前端共用的输入框、标签、依据卡片和反馈状态。按字体授权打包，在小屏核对回退字形、长文字与触点。 | 6% |
| Android 工程、首页与记录库 | 陈柏睿 `baiyi060404` | 建工程、接导航和模块装配，实现对话／记录切换、草稿、时间线与标签筛选。把可构建的工程交给李宗欣，按 `recordId` 对接详情。 | 11% |
| Android 分享、详情与纠正 | 陈柯男 `Rophocale-KBlue` | 接收系统分享文字，在详情展示原文、建议依据和实际反馈。实现标签排除、偏好纠正及返回原事项，与陈柏睿验证两个入口打开同一条记录。 | 9% |
| 本地业务核心与公共接口 | 郑嘉文 `LYanl7` | 维护 `CoreAPI`、仓储接口与回执样例，负责保存、查询、反馈、修订和候选发布的事务规则。向前端提供可调用的样例实现，向存储、调度交付读写约定。 | 12% |
| SQLite 存储与查询 | 周恪玄 `34zkx` | 实现仓储接口，把记录、来源版本、标签、证据、决策、反馈和任务落库。向郑嘉文交付事务读写，向陈飞扬交付任务与检查点的读写实现。 | 10% |
| 持久任务与 Agent 调度 | 陈飞扬 `Feion-Chen` | 编排保存后的抽取、上下文查询、建议生成与提交。记录阶段、检查点和重试，接入张洋的算法，向页面提供可查的处理进度。 | 9% |
| 饮食场景、证据与偏好算法 | 张洋 `hydrazZYT` | 把饮食词表、候选和三个算法函数交给陈飞扬，标明版本。结果附原话位置，同一组输入的基线输出和耗时交给林叶鑫做回归。 | 11% |
| 契约、算法回归与流程测试 | 林叶鑫 `Mukyng` | 和林金晶固定验收输入与预期，覆盖重复保存、进程中断、纠正遇到旧任务和完整晚餐流程。按发布包的 SHA-256 在实体手机上复验，给王智壹、李宗欣交机型、结果和缺陷。 | 9% |
| 构建、签名与发布 | 李宗欣 `Ki-K4` | 维护 Gradle 构建与 CI，把核过签名的 APK 原样发到团队仓库，附提交号、SHA-256 和安装说明。将同一份包交林叶鑫做实体机回归。 | 8% |
| **合计** | | | **100%** |

## 开发依赖与交接

### 现在谁可以开工

11 张模块 Issue 已归入 `v0.1.0`。纵向 Android 工程、晚餐样例、业务接口和构建工作流都已合入 `main`。首页和分享共用一个保存接口，详情按 `recordId` 回查。调试构建、测试密钥签名和模拟器启动已在本地跑通。[工程与页面 #14](https://github.com/155TuT/PebblePile/pull/14) · [晚餐材料 #15](https://github.com/155TuT/PebblePile/pull/15) · [构建与签名 #16](https://github.com/155TuT/PebblePile/pull/16) · [业务接口 #17](https://github.com/155TuT/PebblePile/pull/17)

图中绿色节点（`:::ready`）表示产物已交付。箭头从交付人指向接手人，多条箭头汇入时等各项产物齐备。陈柏睿已把马晨曦的组件接入首页和记录库，陈柯男已接入系统分享和详情。360 dp 纵向模拟器上，常规和 200% 字号各通过 32 项设备用例。从两个入口离线保存的原话，结束进程后都能从记录库找回。[组件与截图 #18](https://github.com/155TuT/PebblePile/pull/18) · [前端接入 #22](https://github.com/155TuT/PebblePile/pull/22) · [合并前复验记录](https://github.com/155TuT/PebblePile/blob/bc8b2d949b4c37a561eb232629a37053e204f287/android/ISSUE4_VERIFICATION.md)

#22 已合入。首测手机已安装并启动 CI 调试包，大字号、键盘和 TalkBack 检查已完成。李宗欣接后续打包，组件和测试问题分别由马晨曦、林叶鑫跟进。

林叶鑫已登记首次保存、原样重发和修订冲突的回执。20 项共享契约用例已在内存、SharedPreferences 和 Room 三套仓储上跑通。周恪玄的 SQLite 分支也已通过双入口复验。在 Android 模拟器上从首页和系统分享各存一条原话，强制停止应用，再保留数据升级并冷启动，两条记录的原文和入口都能从详情找回。[原始回执 #20](https://github.com/155TuT/PebblePile/pull/20) · [共享契约用例 #23](https://github.com/155TuT/PebblePile/pull/23) · [SQLite 仓储 #26](https://github.com/155TuT/PebblePile/pull/26)

郑嘉文已交删除预览、确认删除和移除来源引用的接口。#8 的保存入口已接 Room 任务表，首页和系统分享都按回执中的任务编号唤醒 Worker。删除清理在模拟器冷启动后从原检查点完成，再次重开仍只有一份清理任务。[删除契约 #21](https://github.com/155TuT/PebblePile/pull/21) · [调度核心 #24](https://github.com/155TuT/PebblePile/pull/24) · [复验步骤 #25](https://github.com/155TuT/PebblePile/pull/25) · [任务与清理联调 #27](https://github.com/155TuT/PebblePile/pull/27)

张洋用四个晚餐提问各回放三次，候选顺序稳定，引用都能按来源版本找回原话。用户把“优先省事”限定到工作日加班后，周六加班首选轻食便当，周四加班仍首选盖饭。#8 已把抽取、偏好更新和排序接入 Worker，模拟器上的晚餐提问能查到候选顺序和两条经历的原话。[饮食算法与回放基线 #28](https://github.com/155TuT/PebblePile/pull/28) · [调度接入与交接 #29](https://github.com/155TuT/PebblePile/pull/29)

郑嘉文已把排序结果接入 CoreAPI，陈柯男已在详情页接好建议、条件纠正和原决定反馈。周四提问首选盖饭。把“优先省事”限定到工作日加班后，从历史建议中选回首次提问，补记实际吃的热汤面和体验“省时也省事”。在 Android 16 模拟器飞行模式下强停再冷启动，原记录仍同时显示“当时建议：盖饭”和“热汤面”。反馈的决定编号与历史建议一致，两条依据均可回看原话。[详情页 #31](https://github.com/155TuT/PebblePile/pull/31) · [冷启动后的反馈](assets/dinner-feedback-cold-start.png) · [原决定与两条依据](assets/dinner-original-decision.png)

**Android `v0.1.0` 已正式发布。** Actions 在 Android 15 模拟器上通过 96 项设备用例，随后安装签名 APK 并成功启动首页。正式版沿用这份签名包，Release 下载件与候选包的 SHA-256 一致。林叶鑫接这份包做实体机回归。

| Android 0.1.0 | 下载与校验 |
| --- | --- |
| 正式版 | 从 [GitHub Release](https://github.com/155TuT/PebblePile/releases/tag/v0.1.0) 下载并安装 `PebblePile-0.1.0.apk`。[正式发布运行](https://github.com/155TuT/PebblePile/actions/runs/45618461469) |
| 候选包与来源 | [候选包产物](https://github.com/155TuT/PebblePile/actions/runs/45604399762/artifacts/15017268390) · [候选构建运行](https://github.com/155TuT/PebblePile/actions/runs/45604399762) · [候选包与正式标签指向的提交 1eafe7f](https://github.com/155TuT/PebblePile/commit/1eafe7fbba4cd1609376369bc9db07ecc3dda581) |
| 应用版本 | `com.pebblepile.android`，`versionName=0.1.0`，`versionCode=2`。 |
| APK SHA-256 | `d86076f2b6b7f98b7357a79838b016d27aa83b705ad7ea1ae11db6d8390274ca` |

王智壹已把当时的 `main` 保存为本地和远端的 `v0.1.0` 备份分支，两处都指向 `a358216`。这个提交是个人 Beta 重构的起点。重构后的 Android 包可安装时，林金晶接包开展用户回访。[Beta 重构前的备份提交](https://github.com/155TuT/PebblePile/commit/a3582160fd0d3ef5775c80df2f94e08a77620711)

```mermaid
%%{init: {"flowchart": {"nodeSpacing": 12, "rankSpacing": 32, "padding": 5, "wrappingWidth": 150}}}%%
flowchart TD
    accTitle: PebblePile Android v0.1.0 工作依赖
    claim["王智壹 #1<br/>确认范围、分工和首测机"]:::ready
    claim --> project["陈柏睿 #4、陈柯男 #5<br/>交纵向 Compose 工程<br/>首页、分享和详情可运行"]:::ready
    claim --> prep["林金晶 #2<br/>交竞品脚本和访谈提纲"]:::ready
    claim --> sample["林金晶 #2、林叶鑫 #10<br/>交晚餐原话和稳定预期<br/>16 处引文已核对"]:::ready
    claim --> spec["马晨曦 #3<br/>交四类组件的状态和接口规格"]:::ready

    project --> build["李宗欣 #11<br/>本地构建、测试密钥签名<br/>模拟器冷启动通过"]:::ready
    build --> device["首测机已安装并启动 CI 调试包<br/>发布对接：李宗欣 #11"]:::ready
    sample --> api["郑嘉文 #6<br/>交 CoreApi、仓储契约和回执样例"]:::ready
    project --> pages["陈柏睿、陈柯男<br/>首页、分享和详情已接 CoreApi<br/>模拟器回归通过"]:::ready
    api --> pages
    api --> tests["林叶鑫 #10<br/>20 项内存仓储契约测试通过<br/>三种回执已登记"]:::ready
    tests --> suite["林叶鑫 #10 交 20 项共享契约用例<br/>内存和 Android 本地仓储均通过"]:::ready
    spec --> kit["马晨曦 #3<br/>交四类 Compose 组件<br/>360 dp 两档字号回归通过"]:::ready
    project --> kit
    kit --> components["陈柏睿 #4 接入首页、记录库<br/>陈柯男 #5 接入分享、详情<br/>离线保存和重开找回通过"]:::ready
    pages --> components
    components --> componentDevice["首测机已核对字号、键盘和 TalkBack<br/>组件对接：马晨曦 · 测试对接：林叶鑫"]:::ready
    device --> componentDevice
    prep --> research["林金晶 #2<br/>实测两款竞品并访谈用户<br/>整理回访任务"]

    api --> deletion["郑嘉文 #6<br/>交删除预览、确认和移除引用接口<br/>8 项删除契约用例通过"]:::ready
    api --> db["周恪玄 #7 交 Room + SQLite 仓储<br/>郑嘉文接事务读写"]:::ready
    db --> sqliteTests["林叶鑫 #10 的 20 项共享契约在 Room 通过<br/>周恪玄 #7 的文件库关库重开通过"]:::ready
    suite --> sqliteTests
    deletion --> deletionDb["周恪玄 #7 的 SQLite 隔离事务通过<br/>删除标记、回执和清理任务一起提交或回滚"]:::ready
    db --> deletionDb
    components --> entries["陈柏睿的首页、陈柯男的分享均已写入 SQLite<br/>强停后冷启动，两条原话和来源均可查"]:::ready
    db --> entries
    api --> jobs["陈飞扬 #8 交调度核心和 WorkManager 适配器<br/>领取、检查点、暂停和重试通过"]:::ready
    suite --> recoveryCases["陈飞扬 #8 交中断与恢复的复验步骤<br/>林叶鑫 #10 接用例"]:::ready
    deletionDb --> cleanup["陈飞扬 #8 · 删除清理<br/>冷启动从原检查点完成，再次唤醒仍为同一任务"]:::ready
    db --> jobStore["陈飞扬 #8 · Room 任务表<br/>首页和分享按保存回执中的编号唤醒 Worker"]:::ready
    jobs --> jobStore
    jobStore --> cleanup
    jobStore --> recover["陈飞扬、林叶鑫<br/>结束进程再重开，核对检查点和结果条数"]:::ready
    recoveryCases --> recover
    api --> algorithm["张洋 #9 交饮食算法与排序基线<br/>4 个提问各回放 3 次，原话与顺序通过"]:::ready
    sample --> algorithm
    recover --> integration["陈飞扬 #8 · Worker 接入抽取、更新和排序<br/>交候选顺序、算法版本和原话位置"]:::ready
    algorithm --> integration
    integration --> candidateReview["郑嘉文 #6 · 来源、码点区间与修订已核对<br/>候选和依据已发布，反馈可关联原决定"]:::ready
    candidateReview --> dinner["陈柯男 #5 已接建议、纠正和原决定反馈<br/>#10 已复验：当时建议盖饭，实际吃热汤面<br/>冷启动后仍关联同一决定"]:::ready
    entries --> dinner
    components --> dinner

    dinner --> candidate["李宗欣 #11 · 0.1.0 签名候选包已交付<br/>运行 45604399762 · 提交 1eafe7f<br/>下载包的签名与 SHA-256 已核对"]:::ready
    sqliteTests --> candidate
    cleanup --> candidate
    componentDevice --> candidate
    candidate --> release["Android v0.1.0 已正式发布<br/>运行 45618461469<br/>下载包与候选包 SHA-256 一致"]:::ready
    candidate --> qa["林叶鑫 #10 · 实体机回归待做<br/>在同一签名包上走 A01–A09<br/>交机型、实际结果与 SHA-256"]
    release --> backup["王智壹已备份 main<br/>本地与远端 v0.1.0 分支<br/>均指向 a358216"]:::ready
    backup --> beta["王智壹独立完成 Beta 重构<br/>交可安装的 Android Beta 包"]
    beta --> trial["林金晶用 Beta 包回访<br/>按原任务记录完成情况和问题"]
    research --> trial

    classDef ready fill:#e1f2e4,stroke:#347149,color:#143a22,stroke-width:2px
```

### 每项交付怎样验收

| 完成标志 | 前置交付 | 谁交出什么 | 接下来谁可以做什么 |
| --- | --- | --- | --- |
| 验收样例确定 | 模块已认领 | 林金晶给出两次加班经历、一次周末例外和一次纠正，林叶鑫补上预期标签、依据和纠正后的结果，提交同一份样例。 | 郑嘉文据此定接口，张洋开始验证饮食规则。 |
| Android 工程可构建 | 模块已认领 | 陈柏睿和陈柯男交付纵向 Compose 工程。调试包能从首页打开记录库和详情，也能从系统分享保存原话。 | 马晨曦接组件。CI 调试包已在首测机启动，李宗欣接签名候选包构建。 |
| 竞品与访谈记录可查 | 模块已认领 | 林金晶用相同材料实际操作两款竞品，整理用户原有做法、完成情况和匿名原话，给出对应的试用任务。 | 马晨曦和陈柯男据此调整入口，张洋核对条件判断，林叶鑫把可复现的问题补进回归用例。 |
| 接口样例可调用 | 验收样例确定 | 郑嘉文交出业务接口、仓储契约和回执样例。林叶鑫已在内存仓储核对四个写入接口。 | 周恪玄接 SQLite 后交林叶鑫复验。陈飞扬接调度，张洋和郑嘉文核对候选与证据字段。 |
| 共用组件可接入 | Android 工程可构建、组件规格已交付 | 马晨曦交付输入框、标签、依据卡片和状态反馈，附小屏截图与设备用例。 | 陈柏睿和陈柯男已接入各自页面，首测机的键盘、字体和 TalkBack 播报已核对。 |
| 本地读写通过 | 接口样例可调用 | 周恪玄交付真实仓储，郑嘉文把原文、回执和待办任务放进同一事务。林叶鑫确认重开能读原文，重发能拿到同一 `recordId`。 | 陈柏睿、陈柯男可以用真实资料库联调，陈飞扬可以用真实任务表验证恢复。 |
| 算法回放通过 | 接口样例可调用 | 张洋用固定样例跑出标签、原话位置、候选顺序和算法版本。林叶鑫核对重复经历的计数和纠正后的条件。 | 陈飞扬可以把任务中的样例算法换成张洋的实现。 |
| 两个入口可记可查 | 页面已接业务接口、本地读写通过 | 陈柏睿从首页、陈柯男从系统分享各存一条原话。两人重开同一资料库，按各自的编号核对原文。 | 陈柯男接建议和反馈，林叶鑫把两条入口纳入晚餐回归。 |
| 中断任务可恢复 | 本地读写通过 | 陈飞扬用固定返回值跑通领取、检查点和重试。林叶鑫在整理中结束进程，重开后核对结果条数，再验证旧任务遇到新修订时转为 `stale`。 | 陈飞扬和郑嘉文可以在这条恢复路径上联调真实算法与结果提交。 |
| 签名 APK 可安装 | 契约、双入口、组件、算法和恢复均已联调 | 林叶鑫在模拟器上走通晚餐流程。李宗欣交出签名 APK、Actions 运行编号、提交号和 SHA-256。 | 王智壹确认正式发布，林叶鑫接同一份包做实体机回归。 |
| 正式版可下载 | 签名 APK 可安装，晚餐流程已复验 | `v0.1.0` 已公开提供同一份签名 APK。从 Release 下载后，已核对 SHA-256 与候选包一致。 | 用户可以直接安装首版。 |
| Beta 重构有起点 | 正式版已发布，当前 `main` 提交已确认 | 王智壹已将 `main` 的 `a358216` 备份到本地和远端的 `v0.1.0` 分支。 | 王智壹从该提交开始个人重构。 |
| 实体机回归有记录 | 拿到签名 APK 和 SHA-256 | 林叶鑫在实体手机上走 A01–A09，记录机型、系统、实际结果及缺陷，按文末清单补查中断恢复。 | 模块负责人接可复现的问题，林叶鑫在修复包上复验。 |
| Beta 用户回访可开始 | 重构后的 Android 包可安装，竞品记录和访谈材料已整理 | 王智壹交 Beta 包和版本。林金晶请参与者重做原任务，记下完成情况、卡住的步骤和可复现的问题。 | 王智壹接回访结果，安排 Beta 后续修订。 |

## 产品调研与反馈

**同一个人下次再选晚饭，哪种工具能让他少交代一遍，又能看懂建议为什么变了？** 林金晶先整理两款 Android 竞品的操作记录和前期访谈材料，保留每位参与者原先做过的任务。拿到王智壹重构后的 Beta 包，再请参与者重做，对照他原先要补几次背景、现在能否自己找到依据。[前序调研](https://github.com/155TuT/PebblePile/blob/main/docs/research.md) · [竞品与访谈材料](https://github.com/155TuT/PebblePile/blob/main/docs/issue2-research.md)

- **横向体验。** 用豆包或灵光做对话组，用 Notion 移动端或常用手机便签做记录组。各组都录入两次加班经历和一个周末例外，隔一次会话找回依据，改完条件再做一次选择。对话组重新提问，笔记组由使用者翻查、改记并作决定。留下应用版本、记忆设置、实际步骤、耗时、补充背景的次数、纠正结果和关键画面。
- **目标用户。** 计划访谈 8 位近一个月至少三次遇到同类生活选择的人，覆盖 4 位饮食用户、4 位通勤或学习等其他场景用户，其中至少 2 位常用 AI，身份可重合。请每人演示最近一次怎样找旧记录、当时又解释了什么，征得同意后留一条匿名原话或操作记录。Beta 包可用后，计划约其中 4 位重做相同任务，按实际参与人数记录谁能独立完成、卡在哪一步、最想改什么。
- **让反馈进入开发。** 林金晶把 Beta 版本、触发步骤、用户原话和预期结果记到对应 Issue，交王智壹安排修订。涉及原模块的行为时，请陈柯男和马晨曦核对依据入口、张洋核对条件判断、郑嘉文核对保存和回查。王智壹交出修复包后，林金晶请参与者重走原步骤，记下完成数和仍卡住的位置。

## 模块边界与接口

后端随 APK 在手机进程内运行。首页、详情和系统分享只调用 `CoreAPI`。核心决定哪些数据有效、何时提交，通过仓储接口读写资料库。调度器从任务表领取工作，调用算法后把候选交回核心。应用入口负责装配。公共接口只传普通数据，Android 生命周期、SQLite 表结构和模型 SDK 分别留在各自模块里。[系统设计](https://github.com/155TuT/PebblePile/blob/main/docs/system-design.md) · [数据库设计](https://github.com/155TuT/PebblePile/blob/main/docs/database-design.md)

### 业务接口与回执

郑嘉文维护接口版本和以下样例。写请求带 `operationId`，改已有对象再带 `baseRevision`。同一资料库、同一客户端原样重发时返回首次回执。同一标识换了正文，返回 `INVALID_INPUT` 和原因 `OPERATION_ID_REUSED`。用旧修订修改对象，返回 `REVISION_CONFLICT` 和当前修订。页面按 `retryable`、`nextAction` 保留草稿并提示下一步。身份与资料库范围由核心注入。

| 调用 | 输入 | 调用方拿到什么 |
| --- | --- | --- |
| `record_experience` | 文字、时间、采集方式、对话／记录模式，可带已有 `recordId` | 原文、操作回执和待办任务在同一事务提交后，返回 `recordId`、来源及版本、`revision` 和可选 `jobId`。页面此时显示“已保存”。 |
| `query_records`、`get_record` | 时间、标签、分页游标，或详情的 `recordId` | 列表返回稳定记录编号和下一页游标。详情返回原文、有效标签、建议和实际反馈。`get_record` 是本轮补充的按编号读取接口。 |
| `query_context` → 建议 | 对话保存后，`TaskAgent` 传入事项、人物、当前约束和预算 | 核心返回 `ready / empty / unavailable`、`snapshotId` 和精确证据。Agent 按饮食规则筛选、排序，由核心保存 `decisionId`、候选顺序和所用快照。依据不足时提示需补充的条件。 |
| `record_outcome` | 原事项或 `decisionId`、本人选择和实际体验 | 返回 `outcomeId` 和更新任务。详情分别展示当时的建议与后来的实际结果。 |
| `revise_tags`、`update_goal`、`revise_memory` | 目标编号、基准修订、修改内容与范围 | 排除标签后更新筛选。选“仅本次”修改当前事项，选“以后按此条件”保存明确偏好并停用旧推断。回执给出新修订、影响范围与重算任务。 |
| `get_task`、`control_task` | `jobId`，以及继续或取消动作 | 返回阶段、等待原因、检查点和 `nextAction`。重开应用从最近一次已提交的检查点继续。 |

### 算法怎样单独迭代

张洋交付三个可独立替换、单独测试的函数。饮食词表、餐价和清理投入等特征放在 `ScenePackage`。各函数的实现、配置和场景包版本记入 `AlgorithmManifest`，模型通过 `InferencePort` 接入。

- `extract(来源版本, 原文, 场景包)` 返回事件、观察类型、标签候选和对应原话区间。
- `update(有效证据, 人工修订, 当前快照)` 按本人和独立实际经历归并，返回条件偏好候选及支持、反例的证据编号。
- `rank(当前约束, 有效偏好, 候选清单)` 返回排好序的候选编号，以及每项采用的条件与证据编号。

本版至少用两次独立实际经历支持一条推断偏好，本人明确设置优先。证据带 `sourceId`、`sourceVersion` 和按 Unicode 码点计数的原文区间 `[start,end)`。算法在写事务外计算，核心在提交时复查输入修订、任务状态和人工排除，再一并发布结果与检查点。用户在整理途中纠正了条件，旧任务转为 `stale`，新查询立即使用有效条件。

以后换抽取模型或排序方法，先用相同材料重放新旧实现，比较标签命中、引用正确性、建议顺序、耗时和调用量。测试保留两次独立经历、一次重复分享、一次转述和一次纠正。通过后在装配入口切换版本，若出现回归，可切回上一版并用有效证据重算。

## 技术选型怎么定

每项由负责同学评估推荐与备选，用最后一列的样例验证关键行为，和调用方确认后实现选定方案。把选择、理由、适用设备或版本及样例结果写到对应 Issue，交给接入该模块的同学。

| 选型 / 负责人 | 推荐方案 | 备选方案 | 用什么决定 |
| --- | --- | --- | --- |
| Android 界面 / 陈柏睿、陈柯男 | Kotlin + Jetpack Compose，页面和系统分享直接调用本地核心 | React Native 只构建 Android，复用 React 经验，用一层原生桥接 `CoreAPI` | 在团队手机上从分享文字进入编辑页、保存并返回，比较桥接成本和两人接手成本。 |
| 本地存储 / 周恪玄、郑嘉文 | Room + SQLite，用 DAO 管查询与迁移 | `SQLiteOpenHelper` + 显式 SQL | 在同一事务保存原文与任务，连续提交两次、重开查询，核对记录数、来源版本和回执。 |
| 任务执行 / 陈飞扬 | 业务任务表存进度，WorkManager 按系统窗口调度 | 同一张任务表配前台协程，启动和回前台时续跑 | 真机中途结束进程再打开，核对检查点、结果条数与等待原因，在发布说明写明执行时机。 |
| 语义抽取 / 张洋 | 本地词表、别名与句式规则，先覆盖饮食文本 | 通过 `InferencePort` 接获准的模型 API，返回同样的结构化候选 | 用同一组原话比来源定位、转述识别、耗时与调用量。启用远程增强时由用户选择发送片段，离线使用随包规则。 |
| 偏好与候选排序 / 张洋、林叶鑫 | 按条件计分，显式要求先筛选，再按有效证据排序 | 特征和权重版本化的在线逻辑回归 | 重放重复经历和周末例外，比较候选顺序、解释依据及一次纠正的重算成本。 |
| 测试与构建 / 林叶鑫、李宗欣 | JUnit 测算法和契约，AndroidX Test 测设备端读写，GitHub Actions 调 Gradle Wrapper 构建 | 在发布机运行相同检查和签名构建，真机按验收脚本回归 | 另一位同学能从同一提交复现检查，并从 Release 安装通过验收的 APK。 |

Android 实现可从官方文档起步。[Compose](https://developer.android.com/compose) · [接收系统分享](https://developer.android.com/training/sharing/receive) · [Room](https://developer.android.com/training/data-storage/room) · [WorkManager](https://developer.android.com/develop/background-work/background-tasks/persistent)

## Issue 与 PR 怎样交接

- **开单。** 在 `v0.1.0` 里程碑写明模块负责人、依赖的 Issue、完成标志和下游接手人。同一模块分批交付时，分别列出可接手的产物。例如郑嘉文可以先交接口样例，真实事务实现另列一项。
- **交接。** 上游把 PR、样例或 APK 链接贴到 Issue，注明版本并通知下游。接手人跑通约定样例后回写结果。遇到阻塞就附触发输入、实际回执和关联 Issue，由王智壹协调相关负责人。
- **合并。** 一个 PR 交一项可验收改动，从功能分支或 Fork 提交，关联 Issue 并附检查结果。公共接口优先新增可选字段。需要修改字段含义时，郑嘉文同步版本和样例，请受影响的调用方评审，检查通过后合并。[仓库协作约定](https://github.com/155TuT/PebblePile/blob/main/CONTRIBUTING.md)
- **转入 Beta。** 王智壹从已备份的 `main` 开始个人重构。交林金晶试用时，写清 Beta 包的下载入口和版本。林金晶沿用前期竞品脚本和访谈任务，把回访结果记在对应的 Beta 版本下。

## 怎样验收和发版

**首版已发布。** 团队仓库提供 Android 8.0（API 26）及以上系统可安装的签名 APK。正式附件、候选包和校验记录对应同一提交。李宗欣保管发布签名材料，林叶鑫用正式附件的校验值登记后续复验。[Android v0.1.0](https://github.com/155TuT/PebblePile/releases/tag/v0.1.0)

**实体机回归待做。** 林叶鑫接同一份签名包，按下面的清单检查。报告登记所测版本、APK 校验值、机型和 Android 版本，每项填写实际结果。

| 真机检查 | 通过条件 |
| --- | --- |
| 安装与第一次使用 | 一位模块作者以外的同学从正式 Release 下载签名 APK，核对 SHA-256，在干净 Android 环境安装。空库离线记一条自选文字，退出重开可读，分享入口也能保存。记下机型和 Android 版本。[下载 Android v0.1.0](https://github.com/155TuT/PebblePile/releases/tag/v0.1.0) |
| 建议、依据与反馈 | 输入两次独立经历，按标签找回原话。换一项预算或工作日条件再问，核对候选和引用。补记的实际选择回到同一事项。 |
| 纠正与恢复 | 同一操作重试只生成一条记录。排除标签、收窄偏好，再让旧任务返回，检查当前查询和建议使用新条件。整理中结束进程，重开后从检查点恢复。 |
| 小屏与交付 | 360 dp 宽的页面能输入、点开依据、完成纠正，主要操作触点至少 48 dp。非打包同学按 README 复现构建，核对测试通过的提交、签名 APK 与 Release 标签。 |

实体机上出现安装失败、确认保存后丢失、建议引用失效或纠正后仍用旧条件时，林叶鑫把版本、操作和实际回执交给模块负责人。王智壹安排修复，李宗欣交修复包和新的 SHA-256，林叶鑫用原步骤复验。Beta 用户回访另由林金晶跟进，在试用记录里注明参与者拿到的重构版本。
