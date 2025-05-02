# “开源软件供应链点亮计划——暑期2025”项目提案

## 项目简介

今年，中科院软件所与华为 openEuler 项目共同举办了 [“开源软件供应链点亮计划——暑期2025”](https://summer-ospp.ac.cn/) 项目。该项目与 Google Summer of Code 形式类似：开源社区提供项目需求并提供导师（mentor），在校学生利用暑期时间进行开发，主办方为顺利完成的项目提供一定额度的奖金。无论 GSoC 还是这次的“点亮计划”，都是一种非常好的开源实践范式，能够有效地增进高校学生对开源的理解、增加与真实社区的接触，并积累宝贵的经验。

本次 OI Wiki 有意作为社区加入这一计划，提供若干项目需求。**欢迎有能力、有热情、有时间的小伙伴们参加**。OI Wiki 愿意和大家一起，为国内的开源生态添砖加瓦。

<sub> _感谢上方来自 [TUNA](https://tuna.moe/blog/2020/ospp-summer-2020/) 的文案_ </sub> 

**Note:**
- 决定报名之后建议邮件与导师联系并介绍一下自己，最好同时将邮件 cc 给 hi@oi-wiki.org 和合作导师
- 本次活动 OI Wiki 将使用 Telegram 群组进行协同，建议先注册并加入我们的群组。
- 项目内容可以适当调整，欢迎与我们讨论具体细节。

## [需求列表](https://summer-ospp.ac.cn/org/orgdetail/5003a9d5-4dfa-4568-9d56-4320c68b46f1?lang=zh)

### 0. [OI Wiki 外链自动存档和链接替换系统](https://summer-ospp.ac.cn/org/prodetail/255000466?list=org&navpage=org)
- 项目描述：OI Wiki 在编写过程中参考了大量外部资源， 同时这些资源在已有内容之上可能有更丰富的细节，经常能够帮助读者更深入地理解页面上的内容。然而，这些外部链接指向的内容有可能因变动而变得无法访问，影响学习质量和使用体验。本项目预期通过自动将外部链接提交诸如互联网档案馆的存档服务并附于原链接后面，以及定期扫描并自动替换不可访问的链接，来保证外部资源的可访问性，从而达到预期目的。
- 项目难度：高
- 项目社区导师：Coelacanthus
- 导师联系方式：[coelacanthus@oi-wiki.org](mailto:coelacanthus@oi-wiki.org)
- 合作导师及联系方式：ksyx [ksyxmeow@outlook.com](mailto:ksyxmeow@outlook.com)
- 项目技术要求
  - 能使用 Git/GitHub 等工具进行协作开发。能使用邮件/IM等工具与社区成员交流
  - 熟悉一门脚本语言，如 Python
  - 对网页前端以及诸如 GitHub Actions 的 CI 脚本有一定了解
  - 热爱算法及数据结构
- 项目产出要求
  - 在 PR 合入主线时执行 CI 将新增的外部资源提交到存档服务（例如：互联网档案馆）
    - Bonus: Benchmark 不同存档方案优缺点
  - 在从 markdown 编译生成 HTML、LaTeX 或 Typst 的过程中添加对存档服务提供的外部资源的引用
    - Bonus: 维护外部资源在 PDF 等格式 （编译自 LaTeX）下的无障碍 accessibility
  - 定期扫描 repo 并将不可用的链接替换为存档链接，提高外部资源的可用性
    - Bonus: 利用 RAG 技术选择合适的外部资源
### 1. [OI Wiki Markdown 转换 LaTeX 导出印刷用途 PDF 项目](https://summer-ospp.ac.cn/org/prodetail/255000420?list=org&navpage=org)
- 项目描述：纸质版的 OI Wiki 对于一些没有互联网访问的使用情况（例如赛时参考和不在机房的 OI 选手）有着重要的价值。本项目旨在，基于现有的 PDF 导出实现，针对印刷用途进行一些针对性的优化来减少页数和方便索引。在此之上，针对灰度打印做进一步优化，从而在保持可用性的同时降低打印成本。
- 项目难度：高
- 项目社区导师：ksyx
- 导师联系方式：[ksyxmeow@outlook.com](mailto:ksyxmeow@outlook.com)
- 项目技术要求
  - 能使用 Git/GitHub 等工具进行协作开发。能使用邮件/IM等工具与社区成员交流
  - 熟悉排版格式和工具，主要是 Markdown、Typst 和 LaTeX
  - 熟悉 remark 工具链，对 parser 结构有一定了解
  - 热爱算法及数据结构
- 项目产出要求：
  - 针对印刷用途进行特定优化，从而减少页面数量，可参考 https://github.com/OI-wiki/OI-Wiki-export/issues/93 列出的内容改进 clang-format 规则、图片尺寸计算和避免不必要的行距。
  - 使得导出内容更加定制化，满足使用者不同阶段的需求。可参考 https://github.com/OI-wiki/OI-Wiki-export/issues/24 的讨论计算内链闭包从而使得导出的页面范围选择更为灵活，以及只导出 C++/Python 语言的代码块。
  - 改进当前的内链和外链索引和标记方式以方便更便捷和快速的索引，例如加入内链文本对应的页码等。
  - 针对灰度印刷进行优化，参考 https://github.com/OI-wiki/OI-wiki/issues/4346 中的讨论以及往届的灰度化算法，在灰度化图片时用从正文中提取的颜色文字以及对应的色标作为图例附于图片附近，从而使灰度化算法更加实用
- 相关的开源软件仓库：
  - https://github.com/OI-wiki/OI-Wiki-export