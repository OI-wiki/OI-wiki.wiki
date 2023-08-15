# “开源软件供应链点亮计划——暑期2023”项目提案

## 项目简介

今年，中科院软件所与华为 openEuler 项目共同举办了 [“开源软件供应链点亮计划——暑期2023”](https://summer-ospp.ac.cn/) 项目。该项目与 Google Summer of Code 形式类似：开源社区提供项目需求并提供导师（mentor），在校学生利用暑期时间进行开发，主办方为顺利完成的项目提供一定额度的奖金。无论 GSoC 还是这次的“点亮计划”，都是一种非常好的开源实践范式，能够有效地增进高校学生对开源的理解、增加与真实社区的接触，并积累宝贵的经验。

本次 OI Wiki 有意作为社区加入这一计划，提供若干项目需求。**欢迎有能力、有热情、有时间的小伙伴们参加**。OI Wiki 愿意和大家一起，为国内的开源生态添砖加瓦。

<sub> _感谢上方来自 [TUNA](https://tuna.moe/blog/2020/ospp-summer-2020/) 的文案_ </sub> 

**Note:**
- 决定报名之后建议邮件与导师联系并介绍一下自己，最好同时将邮件 cc 给 hi@oi-wiki.org 和合作导师
- 本次活动 OI Wiki 将使用 Telegram 群组进行协同，建议先注册并加入我们的群组。
- 项目内容可以适当调整，欢迎与我们讨论具体细节。

## [需求列表](https://summer-ospp.ac.cn/org/orgdetail/5003a9d5-4dfa-4568-9d56-4320c68b46f1?lang=zh)

### 0. [撰写、完善 OI Wiki 上的算法、数据结构条目](https://summer-ospp.ac.cn/org/prodetail/235000256?list=org&navpage=org)
- 项目描述：OI Wiki 是一个编程竞赛知识整合站点，提供有趣又实用的编程竞赛知识以及其他有帮助的内容，帮助广大编程竞赛爱好者更快更深入地学习编程竞赛。然而，算法与数据结构知识迭代更新较快，仍有很多 OI Wiki 尚未涉及的内容。本项目目标是选定若干新颖有趣的 topic，并将其引入 OI Wiki。寻找有趣的 topic 可以参考 Issue 中的 Iteration Plan，[e-maxx-eng](https://cp-algorithms.com/)， [AlgoWiki](https://wiki.algo.is/) ，以及 NOI 考纲等资料 。
- 项目难度：基础
- 项目社区导师：Marcythm
- 导师联系方式：marcythm@gmail.com
- 合作导师联系方式（选填）：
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
  - https://github.com/OI-wiki/OI-Wiki

### 1. [针对打印版的无障碍阅读改进](https://summer-ospp.ac.cn/org/prodetail/235000253?list=org&navpage=org)
- 项目描述：OI Wiki 的 PDF 导出版本使用的过程中发现了一些不利于灰度打印的可读性问题，例如部分图片使用颜色作为主要特征，且在图论部分下该问题出现的情况较多，例如将图中的某些点和边标记为不同的颜色等。如果使用灰度打印，虽然可以勉强将不同颜色区别开来，但是相关的文字描述仍然使用颜色可能会对读者造成困惑。目前提出的方案有考虑在图片中使用线条风格粗细或者自适应灰度等特征，并生成图例进行标识。此外，部分页面使用了 ASVG 和 APNG 格式的动态图片来描述算法过程，但在打印版中大多只显示第一帧，而第一帧包含的信息可能是所有帧中最少的。对此一种可行的方案是单独储存关键帧的时间戳或图像本身并在 markdown 文件中进行标记。See Issue #4346，感谢 sf 提出本项目。
- 项目难度：高
- 项目社区导师：ksyx
- 导师联系方式：ksyxmeow@outlook.com
- 合作导师联系方式：Coelacanthus CoelacanthusHex@gmail.com
- 项目产出要求：
  - 对图像进行处理使得不同颜色在灰度下仍能得到有效区分，并根据需要适当修改文字格式或文本使得图文对应
  - 设计一种关键帧标记方式，并实现一个简易工具方便用户进行手动选择
  - 在导出项目中实现关键帧图像提取、排版和输出
  - 尝试实现以如帧差、动画运动方向等作为判断依据的简单的关键帧识别机制
- 项目技术要求：
  - 熟悉基本算法及图像处理基本概念
  - 熟悉排版格式和工具，主要是 Markdown 和 LaTeX
  - 熟悉动画图像格式 ASVG 和 APNG
- 相关的开源软件仓库列表：
  - https://github.com/OI-wiki/OI-Wiki-export
  - https://github.com/OI-wiki/OI-wiki

### 2. [基于 typst 的 PDF 导出工具](https://summer-ospp.ac.cn/org/prodetail/235000254?list=org&navpage=org)
- 项目描述：OI Wiki 现有一个基于 LaTeX 的 PDF 导出工具，但是 LaTeX 有一些不易解决的缺点，其中最为明显的是编译时间长（当前 OI Wiki 全站需要 50 分钟来编译），难以利用增量编译。Typst 是新兴的排版工具，功能较为全面，性能高，故本项目意图实现一个新的基于 Typst 的 PDF 导出工具，以解决 CI 运行时间过长，用户难以在本地运行的缺点。
- 项目难度：高
- 项目社区导师：Coelacanthus
- 导师联系方式：[CoelacanthusHex@gmail.com](mailto:CoelacanthusHex@gmail.com)
- 合作导师联系方式：ksyx ksyxmeow@outlook.vom
- 项目产出要求：
  - 编写现有文档到 Typst 的转换工具
  - 要求产生的 PDF 格式上满足打印的需求
- 项目技术要求：
  - 熟悉排版格式和工具，主要是 Markdown、Typst 和 LaTeX
  - 熟悉 remark 工具链
  - 对 parser 编写有一定了解
- 相关的开源软件仓库列表：
  - https://github.com/OI-wiki/OI-Wiki-export
  - https://github.com/OI-wiki/OI-wiki
  - https://github.com/typst/typst
  - https://github.com/OI-wiki/remark-typst

### 3. [减轻 PDF 导出的 CI 压力](https://summer-ospp.ac.cn/org/prodetail/235000255?list=org&navpage=org)
- 项目描述：OI Wiki 现有一个基于 LaTeX 的 PDF 导出工具，但是 LaTeX 有一些不易解决的缺点，其中最为明显的是编译时间长（当前 OI Wiki 全站需要50分钟来编译）。此外，每次 CI 都重新完全构建不仅拖慢了协作进程，加之 GitHub actions 单文件 artifact 也会打成 zip 的现状，会导致 CI artifact 使用频率降低。为此，本项目通过减少 CI artifact 的体积来促进 PDF 版本在导出前得到检查，确保导出质量。在实现时应该注意到修改图片有着相当于修改章节内容的效果。
- 项目难度：高
- 项目社区导师：crystalwinter
- 导师联系方式：[thecrystalwinter@protonmail.com](mailto:thecrystalwinter@protonmail.com)
- 合作导师联系方式（选填）：
- 项目产出要求：
  - 计算 PR 所影响的章节并验证所改变章节的 PDF 可以被重新生成
  - 在生成成功后根据 diff 中改变的行或者图片等 asset 信息生成新旧 PDF 的比较，以此向 reviewer 展示对 PDF 的改变，要求通过 edit 等方式避免触发邮件通知最小化邮件轰炸
- 项目技术要求：
  - 熟悉排版格式和工具，主要是 Markdown 和 LaTeX
  - 熟悉 git api，CI 开发和基础算法
- 相关的开源软件仓库列表：
  - https://github.com/OI-wiki/OI-Wiki-export
  - https://github.com/OI-wiki/OI-wiki

### 4. [Remark.js 插件：实现 Pymdownx Tabbed 语法](https://summer-ospp.ac.cn/org/prodetail/235000368?list=org&navpage=org)
- 项目描述：目前 pymdownx 的 tabbed 语法已经在 OI Wiki 的文档中得到了广泛的运用。然而我们基于 remark 生态编写的周边基础工具链目前并不支持该语法。因此自动格式化机器人和pdf导出工具均无法正确处理这样的情况。为了改变这样的现状，本项目需要学生编写 remarkjs 和 micromark 插件，为 remark 添加该功能的支持。
- 项目难度：高
- 项目社区导师：mgt
- 导师联系方式：[mgt@oi-wiki.org](mailto:mgt@oi-wiki.org)
- 项目产出要求：
  - 实现可以正确序列化和反序列化pymdownx的tabbed语法的remark插件和micromark插件。支持 [代码块语法](https://squidfunk.github.io/mkdocs-material/reference/content-tabs/#grouping-code-blocks) 即可。学生可参考往年类似项目: https://github.com/oi-wiki/remark-details 。
- 项目技术要求
  - 熟悉 typescript 和 remark 生态
  - 熟悉 GitHub 的使用，能与社区成员进行合作

### 5. [基于 Gradio 的文本到三维生成 webui APP / 3D generation webui via gradio](https://summer-ospp.ac.cn/org/prodetail/235000257?list=org&navpage=org)
-  项目描述 / Description：随着图像到三维和文本到三维生成技术的快速发展，许多最新技术被应用于三维生成。然而，复杂的环境设置限制了三维生成管道的使用。这个项目旨在实现一个Gradio应用程序，简化文本到三维生成技术的用户体验。With the rapid advancement of image-to-3d and text-to-3d generation, many recent techniques are applied to 3D generation. However, the complicated environment setup limits the usage of 3D generation pipeline. This project aims to implement a Gradio app that simplifies the user experience.
- 项目难度 / Difficulty：高 High
- 项目社区导师：ir1d
- 导师联系方式：[Ir1d@protonmail.com](mailto:Ir1d@protonmail.com)
- 合作导师联系方式（选填） / Co-Mentors (Optional)：
- 项目产出要求 / Expected Outcome：
  - 基于 Gradio 的 web app / Gradio Web APP
- 项目技术要求 / Technical Requirements：
  - 熟悉 Gradio 框架 / Familiarity with Gradio framework
- 相关的开源软件仓库列表：
  - https://github.com/OI-wiki/OI-wiki
  - https://github.com/VITA-Group/NeuralLift-360