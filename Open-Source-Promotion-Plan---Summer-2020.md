# “开源软件供应链点亮计划——暑期2020”项目提案

## 项目简介

今年，中科院软件所与华为 openEuler 项目共同举办了 [“开源软件供应链点亮计划——暑期2020”](https://isrc.iscas.ac.cn/summer2020/) 项目。该项目与 Google Summer of Code 形式类似：开源社区提供项目需求并提供导师（mentor），在校学生利用暑期时间进行开发，主办方为顺利完成的项目提供一定额度的奖金。无论 GSoC 还是这次的“点亮计划”，都是一种非常好的开源实践范式，能够有效地增进高校学生对开源的理解、增加与真实社区的接触，并积累宝贵的经验。

本次 OI Wiki 有意作为社区加入这一计划，提供若干项目需求。**欢迎有能力、有热情、有时间的小伙伴们参加，也欢迎小伙伴们在截止日期（5.29）前提出更多需求**。OI Wiki 愿意和大家一起，为国内的开源生态添砖加瓦。

<sub> _感谢上方来自 [TUNA](https://tuna.moe/blog/2020/ospp-summer-2020/) 的文案_ </sub> 

**Note:**
- 决定报名之后建议邮件与导师联系并介绍一下自己，最好同时将邮件 cc 给 hi@oi-wiki.org
- 本次活动 OI Wiki 将使用 Telegram 群组进行协同，建议先注册并加入我们的群组。
- 在截止日期（5.29）前项目内容是可以灵活调整的，欢迎与我们讨论具体细节。

## 需求列表

### 1. 撰写、完善 OI Wiki 上的内容 
- 项目标题：撰写、完善 OI Wiki 上的内容
- 项目描述：OI Wiki 是一个编程竞赛知识整合站点，提供有趣又实用的编程竞赛知识以及其他有帮助的内容，帮助广大编程竞赛爱好者更快更深入地学习编程竞赛。然而，算法与数据结构知识迭代更新较快，仍有很多 OI Wiki 尚未涉及的内容。本项目目标是选定若干新颖有趣的 topic，并将其引入 OI Wiki。寻找有趣的 topic 可以参考 [e-maxx-eng](https://cp-algorithms.com/)， [AlgoWiki](https://wiki.algo.is/) 等资料 。
- 项目难度：中
- 项目社区导师：ir1d
- 导师联系方式： sirius.caffrey@gmail.com
- 合作导师联系方式（选填）：Falsyta falsyta@pku.edu.cn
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

### 2. 改进前端渲染框架
- 项目标题：改进前端渲染框架
- 项目描述：当前，OI Wiki 使用 mkdocs 作为静态页面生成引擎。然而由于 mkdocs 并非专门为 Wiki 类项目设计，因而与我们的需求存在较大差距，此外还难以实现对语法和页面的定制。因此，目前 OI Wiki 正在将前端迁移到基于 React 和 GraphQL 的页面生成框架 Gatsby 上，从而实现对页面的深度定制。目前，我们已经实现了基本的框架代码（见下面的仓库）。然而它还不尽完善，我们希望为它添加更多的功能，覆盖用户的需求。
- 项目难度：中
- 项目社区导师：mgt/Enter-tainer
- 导师联系方式：mgt@oi-wiki.org
- 合作导师联系方式（选填）：hi@oi-wiki.org
- 项目产出要求：
   - 与目前编码风格保持一致，尽量以 Typescript 为主要编程语言
   - 完善项目的 Typescript 支持，将部分使用 Javascript 书写的旧代码迁移至 Typescript
   - 为现有的框架添加 Blog / Changelog 功能
   - 尽可能实现 i18n 功能，为页面及框架提供中英双语支持
   - 对接相关后端服务，为现有的框架添加代码运行功能
   - 对用户提交的推荐链接根据 vote 高低的顺序进行展示
   - 协助解决目前项目中存在的 issue
- 项目技术要求：
   - 前端开发的相关知识（HTML/CSS/Javascript/Typescript/React）
   - 能使用 Git 进行协作开发
- 相关的开源软件仓库列表：
   - https://github.com/OI-wiki/gatsby-oi-wiki
- License: Apache https://github.com/OI-wiki/gatsby-oi-wiki/blob/master/LICENSE

### 3. 完善基于 Unified AST 的 markdown 基础设施

- 项目标题：完善基于 Unified AST 的 markdown 基础设施
- 项目描述：在即将上线的新前端中，为了支持我们的诸多 markdown 自定义语法， OI Wiki 使用 remark 作为 markdown parser，并使用 rehype 生成对应的 html 页面。

首先，我们希望能够基于现有的 Unified AST，生成相应的 LaTeX code 并导出排版优美的 pdf 文档。OI Wiki 开发过一版导出工具（见下面的仓库 remark-latex），但是由于缺乏维护，对于图片等语法的支持不够完善，使用起来也需要大量人工操作。我们希望能够基于 Unified AST 及现有实现，改进或重构出一个较优美的 markdown 转 LaTeX 导出工具。此外，上游社区也有一些优秀的 LaTeX AST 实现供参考（见下面的 latex-utensils 及 LaTeX.js）。

其次，为了让多人协作的 markdown 文件更整齐，我们采用了 remark-lint 来规范 markdown 中内容的格式。目前 OI Wiki 的格式化工具见下方 linter 仓库，启用的格式化规则见 https://github.com/OI-wiki/OI-wiki/blob/master/.remarkrc ，但是目前的实现还不够完善，比如对于公式两侧添加若干多余的空格、details 语法限制过严等等。我们希望通过这个项目，规范整理 lint 规则。

- 项目难度：中
- 项目社区导师：ir1d
- 导师联系方式： sirius.caffrey@gmail.com
- 项目产出要求：
   - 尽量自动化导出 LaTeX 的流程
   - 尽量优化 markdown lint 规则，避免冗余空格
   - 代码易于维护
   - 添加文档及测试
- 项目技术要求：
   - 能使用 Git 进行协作开发
   - 基本 LaTeX 知识
   - 基本 Javascript 知识
- 相关的开源软件仓库列表：
   - https://github.com/tamuratak/latex-utensils
   - https://github.com/syntax-tree/mdast
   - https://github.com/michael-brade/LaTeX.js
   - https://github.com/OI-wiki/remark-latex
   - https://github.com/OI-wiki/linter
   - https://github.com/OI-wiki/remark-details
   - https://github.com/OI-wiki/remark-math-space
- License: Apache https://github.com/OI-wiki/gatsby-oi-wiki/blob/master/LICENSE

### 4. 测试数据生成工具
- 项目标题：测试数据生成工具
- 项目描述：在即将上线的新前端中，我们希望能添加一些辅助竞赛选手的实用工具。测试数据生成工具就是其中之一。在解题过程中，选手往往会有自己造一些样例数据的需求，我们希望能设计一个前端工具来简化这一流程。目前有一些类似的工具供参考，如 cyaron，testlib， Tree-Generator （见下方仓库）。
- 项目难度：中
- 项目社区导师：Billchenchina
- 导师联系方式：billchenchina2001@gmail.com
- 项目产出要求：
   - 设计并实现一个测试数据生成工具
   - 添加文档及测试用例
- 项目技术要求：
   - 前端开发的相关知识（HTML/CSS/Javascript/Typescript/React）
   - 数据结构与算法基础
   - 能使用 Git 进行协作开发
- 相关的开源软件仓库列表：
   - https://github.com/luogu-dev/cyaron
   - https://github.com/MikeMirzayanov/testlib
   - https://github.com/ouuan/Tree-Generator
- License: Apache https://github.com/OI-wiki/gatsby-oi-wiki/blob/master/LICENSE

### 5. 翻译活动（Import）

-  项目标题：OI Wiki 引入计划
-  项目描述：在 wiki 的编写过程中需要参考大量的外界资料以使得 wiki 质量更高、更为完善及更易读。本项目主要工作内容为参考、翻译外文资料并将其融入 OI Wiki 现有内容中。
-  项目难度：中
-  项目社区导师：Marcythm 
-  导师联系方式：marcythm@gmail.com
-  合作导师联系方式（选填）：ksyx ksyxmeow@outlook.com
-  项目产出要求：
	- 完成部分的参考资料和现有内容的合并工作
-  项目技术要求：
	- 具有一定的英语能力
	- 能使用 Git 进行协作开发
	- 熟悉 Markdown 和 MathJax 语法
	- 热爱算法与数据结构
	- 具有翻译经验者优先
- 相关的开源软件仓库列表：
	- https://github.com/OI-wiki/OI-wiki/
	- https://cp-algorithms.com/
	- https://wiki.algo.is/
	- https://opendatastructures.org/ods-cpp.pdf
- License: CC-BY-SA https://creativecommons.org/licenses/by-sa/4.0/deed.zh

### 6. 翻译活动（Export）
-  项目标题：OI Wiki 国际化
-  项目描述：OI Wiki 上收录了大量优质的算法内容，但是他们主要是以中文编写的，会对外国友人的学习造成一定的障碍，因此为了更好的扩大 OI Wiki 的影响力和帮助到更多的人，开展本项目。本项目主要内容为将 OI Wiki 上现有的内容按照格式要求翻译成英文。
-  项目难度：中
-  项目社区导师：ksyx
-  导师联系方式：ksyxmeow@outlook.com
-  合作导师联系方式（选填）： Marcythm marcythm@gmail.com 
-  项目产出要求：
	- 将部分现有页面（含图片内的中文）翻译成英文
-  项目技术要求：
	- 具有一定的英语能力
	- 能使用 Git 进行协作开发
	- 熟悉 Markdown 和 MathJax 语法
	- 热爱算法与数据结构
	- 具有翻译经验者优先
- 相关的开源软件仓库列表：
	- https://github.com/OI-wiki/OI-wiki/
- License: CC-BY-SA https://creativecommons.org/licenses/by-sa/4.0/deed.zh

### 7. 编修、清理、校订 OI Wiki 文档

-  项目标题：编修、清理、校订 OI Wiki 的文档
-  项目描述：OI Wiki 上收录了大量优质的算法内容，但是仍有相当多的页面在语言表述上较为随意，会对大家学习体验与效果产生一定的影响。本项目希望能将 OI Wiki 上现有的内容按照格式要求进行合理的编修、调整格式、清理、校订。
-  项目难度：中
-  项目社区导师：Marcythm 
-  导师联系方式：marcythm@gmail.com 
-  合作导师联系方式（选填）： hi@oi-wiki.org
-  项目产出要求：
	- 梳理部分现有页面的语言风格及表述
-  项目技术要求：
    - 具有文档 / wiki 维护经验
    - 熟悉 Wiki 语言风格
	- 能使用 Git 进行协作开发
	- 熟悉 Markdown 和 MathJax 语法
	- 热爱算法与数据结构	
- 相关的开源软件仓库列表：
	- https://github.com/OI-wiki/OI-wiki/
- License: CC-BY-SA https://creativecommons.org/licenses/by-sa/4.0/deed.zh
