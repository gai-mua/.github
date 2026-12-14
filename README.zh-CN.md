# GAI-MUA

<p align="center"><img src="https://grothendiecklab.com/gai-mua/static/img/brand/org-banner.png" alt="GAI-MUA：格罗滕迪克机器"></p>

<p align="center">
<a href="https://doi.org/10.5281/zenodo.24745089"><img src="https://zenodo.org/badge/DOI/10.5281/zenodo.24745089.svg" alt="引擎 DOI"></a>
<a href="https://doi.org/10.5281/zenodo.24745109"><img src="https://zenodo.org/badge/DOI/10.5281/zenodo.24745109.svg" alt="规格 DOI"></a>
<a href="https://doi.org/10.5281/zenodo.24745118"><img src="https://zenodo.org/badge/DOI/10.5281/zenodo.24745118.svg" alt="论文 DOI"></a>
<a href="https://orcid.org/0009-0000-8718-222X"><img src="https://img.shields.io/badge/ORCID-0009--0000--8718--222X-A6CE39?style=flat" alt="ORCID"></a>
<img src="https://img.shields.io/badge/version-1.0.0-536372" alt="版本 1.0.0">
<a href="https://grothendiecklab.com/gai-mua/"><img src="https://img.shields.io/badge/website-demo-informational" alt="网站"></a>
<a href="README.md"><img src="https://img.shields.io/badge/lang-English-blue" alt="English"></a>
</p>

<p align="center"><b>格罗滕迪克机器的工程实现。</b><br>
面向机器数学的研究型组织，以及产出其研究成果的架构。</p>

## GAI-MUA 是什么

**GAI-MUA——格罗滕迪克人工智能数学宇宙架构（Grothendieckian AI Mathematical Universe Architecture）——是格罗滕迪克机器的架构**，这台机器是格罗滕迪克纲领的核心。机器面向数学结构的发现与创造性推理；GAI-MUA 是让它可被建造的架构，也是它必须做成什么、在写下第一行代码之前就已固定的契约。这个名字就是这套架构自身题名的缩写；本组织的存在，就是为了把它实现出来：建造系统、让它受规格约束，并发布它所发现的东西。

## 机器的架构

这套架构立在四项承诺之上，每一项都是对系统"不许做什么"的约束。

- **带类型的数学世界。** 命题、假设、资源与允许的操作都是带类型的对象；世界有版本、可检查，缺失的构造是一条带类型的记录，而不是猜测。
- **拓扑斯原生内核。** 推理基底是九层塔，L0 到 L8：语境 site、带注意力作为限制映射传输的胞腔层、核激活与下降求解器、障碍头、内部逻辑头，以及和乐与基变换。下降同时是注意力与证明的引擎：语境是一个 site，证据是它上面的层，结论是一个整体截面——只在局部数据能粘合之处存在。
- **按覆盖准入的专家。** 证明专家是能力区域的开子拓扑斯；只有当各区域覆盖全部目标时，一个专家族才被准入；覆盖是检查出来的，不是打分出来的。
- **使用者或研究者可以重放的记录。** 每一步都内容寻址、签名、可重放；每一个结论都由 Lean 4 内核判定。模型负责提议，内核负责证明。三层元层 M1–M3 把引擎自身的失败变成类型化的障碍与修复假设，且受一部宪章约束：没有任何组件评判它自己的产物。

## 这个组织做什么

本组织承担**格罗滕迪克机器的工程实现**，并发布这一架构所产出的研究成果：

| | |
|---|---|
| **工程** | 引擎：内核、路由专家、记录、评测与复现脚本 |
| **契约** | 工程规格：每一条要求都追溯到实现它的代码与测试 |
| **研究** | 引擎产出的论文，每一篇都带有 Lean 记录 |

引擎按设计是通用的。它的第一次战役产出了 Alien Hodge Motives 系列论文；同一套架构是为承载更多数学发现而建造的，也供其他人用来做他们自己的发现。

## 这个组织里有什么

四个仓库，三类对象，一条证据链。引擎是跑起来的代码；规格是它必须遵守的契约；论文报告它发现了什么，并带有让每个结果可被检查的 Lean 记录。你现在读到的组织主页，是通往这三者的入口。

## 安装与使用引擎

引擎从源码安装：`uv` 加上经 `elan` 安装的 Lean 4 工具链；`gaimua doctor` 报告本机能运行什么，并选择执行模式。`gaimua prove` 返回内核接受的证明、每个目标背后的专家与本次运行的记录——或者搜索停止处的精确障碍。MCP 服务器把内核开放给任何语言模型：模型可以拿任何想法去检验，但不能准入、签名或晋升结果。发布中的每一个数字都有脚本复现。

## 纲领的层次

```
格罗滕迪克纲领
└── 格罗滕迪克机器（S01）
    └── GAI-MUA：格罗滕迪克人工智能数学宇宙架构
        ├── 工程规格 1.0.0 版
        ├── GAI-MUA Math 1.0（Topos-MoE）——引擎
        └── 论文
            ├── Alien Hodge Motives and Grothendieck's Standard Conjectures
            └── AHM II · AHM III · AHM IV · AHM V
```

## 仓库

| 仓库 | 内容 | 许可 |
|---|---|---|
| [gai-mua-math](https://github.com/gai-mua/gai-mua-math) | 引擎：Python 软件包、Lean 4 内核、测试、复现脚本 | Apache-2.0 |
| [gai-mua-spec](https://github.com/gai-mua/gai-mua-spec) | 工程规格 1.0.0 版（1,724 页） | CC BY-NC 4.0 |
| [gai-mua-math-paper](https://github.com/gai-mua/gai-mua-math-paper) | 引擎论文 | CC BY 4.0 |
| [alien-hodge-motives](https://github.com/gai-mua/alien-hodge-motives) | Alien Hodge Motives and the Standard Conjectures | CC BY 4.0 |

## 实验室

GAI-MUA 是 **[Grothendieck Lab](https://grothendiecklab.com/)** 的核心项目，该实验室是 WiseMotif.ai 的研究实验室：[纲领](https://grothendiecklab.com/programme/) ·
[机器](https://grothendiecklab.com/machine/) · [方法](https://grothendiecklab.com/method/) ·
[开放问题](https://grothendiecklab.com/open/) · [实验室](https://grothendiecklab.com/lab/)。

## 引用

引用你所使用的那一件：引擎引它的软件 DOI，规格引它的 DOI，某个结果引报告它的论文。每个仓库都带 `CITATION.cff`，网站给出同样的标识。

## 许可

引擎的代码与 Lean 库为 Apache-2.0；规格为 CC BY-NC 4.0，其中的代码清单另按 Apache-2.0；论文为 CC BY 4.0。每个仓库在自己的 `LICENSE` 中写明许可。

## 作者与 AI 使用

WiseMotif.ai 是一家 AI 原生公司，工作全程在 AI 辅助下完成，包括引擎本身。架构、思想与理论出自作者，作者对工作负责。作品受版权保护。
