# “开源软件供应链点亮计划——暑期2024”项目提案

## 项目简介

今年，中科院软件所与华为 openEuler 项目共同举办了 [“开源软件供应链点亮计划——暑期2024”](https://summer-ospp.ac.cn/) 项目。该项目与 Google Summer of Code 形式类似：开源社区提供项目需求并提供导师（mentor），在校学生利用暑期时间进行开发，主办方为顺利完成的项目提供一定额度的奖金。无论 GSoC 还是这次的“点亮计划”，都是一种非常好的开源实践范式，能够有效地增进高校学生对开源的理解、增加与真实社区的接触，并积累宝贵的经验。

本次 OI Wiki 有意作为社区加入这一计划，提供若干项目需求。**欢迎有能力、有热情、有时间的小伙伴们参加**。OI Wiki 愿意和大家一起，为国内的开源生态添砖加瓦。

<sub> _感谢上方来自 [TUNA](https://tuna.moe/blog/2020/ospp-summer-2020/) 的文案_ </sub> 

**Note:**
- 决定报名之后建议邮件与导师联系并介绍一下自己，最好同时将邮件 cc 给 hi@oi-wiki.org 和合作导师
- 本次活动 OI Wiki 将使用 Telegram 群组进行协同，建议先注册并加入我们的群组。
- 项目内容可以适当调整，欢迎与我们讨论具体细节。

## [需求列表](https://summer-ospp.ac.cn/org/orgdetail/5003a9d5-4dfa-4568-9d56-4320c68b46f1?lang=zh)

### 0. [撰写、完善 OI Wiki 上的算法、数据结构条目](https://summer-ospp.ac.cn/org/prodetail/245000336?list=org&navpage=org)
- 项目描述：OI Wiki 是一个编程竞赛知识整合站点，提供有趣又实用的编程竞赛知识以及其他有帮助的内容，帮助广大编程竞赛爱好者更快更深入地学习编程竞赛。然而，算法与数据结构知识迭代更新较快，仍有很多 OI Wiki 尚未涉及的内容。本项目目标是选定若干新颖有趣的 topic，并将其引入 OI Wiki。寻找有趣的 topic 可以参考 Issue 中的 Iteration Plan，[e-maxx-eng](https://cp-algorithms.com/)， [AlgoWiki](https://wiki.algo.is/) ，以及 NOI 考纲等资料 。
- 项目难度：高
- 项目社区导师：Marcythm
- 导师联系方式：[marcythm@gmail.com](mailto:marcythm@gmail.com)
- 项目产出要求：
  - 编写完整而易于理解的文档，能使初学者快速了解到算法或数据结构的主要思想
  - 使用 C / C++ 完整实现所选的算法数据结构
  - 设计 testcase
  - 协助解决目前项目中存在的 issue
- 项目技术要求：
  - 能使用 Git 进行协作开发
  - 熟悉 C / C++
  - 热爱算法与数据结构
- 相关的开源软件仓库列表：
  - https://github.com/OI-wiki/OI-wiki/
- License: CC-BY-SA https://creativecommons.org/licenses/by-sa/4.0/deed.zh

### 1. [OI Wiki 用户反馈系统](https://summer-ospp.ac.cn/org/prodetail/245000167)
- 项目描述：OI Wiki 是一个编程竞赛知识整合站点，提供有趣又实用的编程竞赛知识以及其他有帮助的内容，帮助广大编程竞赛爱好者更快更深入地学习编程竞赛。然而，OI Wiki 大多数页面由志愿者贡献，质量参差不齐。我们目前无法得知每个页面的质量和用户的声音。本项目计划编写一套用户反馈系统，帮助用户快速反馈阅读页面时遇到的问题。收集用户对页面的评价。便于针对性地改进页面的质量
- 项目难度：高
- 项目社区导师：mgt
- 导师联系方式：[mgt@oi-wiki.org](mailto:mgt@oi-wiki.org)
- 项目技术要求：
  - 能使用 Git/GitHub 等工具进行协作开发。能使用邮件/IM等工具与社区成员交流。
  - 熟悉 HTML，JS，CSS 以及常用的前端框架如Vue，React
  - 熟悉后端，serverless等技术
  - 热爱算法和数据结构
- 项目产出要求：
  - 基于 Cloudflare Worker 或类似技术实现页面评分功能和页面评论功能（具体技术栈待定）
  - 实现页面划词评论功能，支持选择一段文字并对其进行评论。
  - 支持对评论进行增删查改，支持页面迁移，在页面发生移动时能保留原有的评论和评分
  - 额外目标：支持类似 Google Docs/飞书文档/腾讯文档 的旁注显示方式
- 相关的开源软件仓库：
  - https://github.com/OI-wiki/feedback-sys

### 2. [OI Wiki 示例代码与代码块集成测试](https://summer-ospp.ac.cn/org/prodetail/245000294?list=org&navpage=org)
- 项目描述：在 2021 年的时候，OI Wiki 实现了一个简单的代码测试框架，但是有一些缺点：不能处理代码块（即只有功能代码没有 main 函数的示例代码）、对代码的测试仅仅是编译并测试样例，缺乏对 UB 等问题的测试，故需要对其进行重构以满足需求
- 项目难度：高
- 项目社区导师：Coelacanthus
- 导师联系方式：[coelacanthus@oi-wiki.org](mailto:coelacanthus@oi-wiki.org)
- 合作导师及联系方式：ksyx [ksyxmeow@outlook.com](mailto:ksyxmeow@outlook.com)
- 项目技术要求
  - 能使用 Git/GitHub 等工具进行协作开发。能使用邮件/IM等工具与社区成员交流
  - 熟悉 C++，对编译工具的使用有一定了解
  - 熟悉一门脚本语言，如 Python
  - 热爱算法及数据结构
- 项目产出要求
  - 为代码测试集成 ubsan asan 等支持
  - 添加对代码块（只有功能代码不构成完整程序的示例代码）的集成测试支持
  - 额外目标：自动根据数据范围生成随机数据对代码正确性进行 fuzzing test
- 相关的开源软件仓库列表：
  - https://github.com/OI-wiki/OI-wiki/