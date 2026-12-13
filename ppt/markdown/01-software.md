# 软件和软件工程

[章节目录](README.md) · [复习提纲](../../finalexam/README.md) · [软件过程结构](02-process.md) →

原课件标注为第 1 章。共 18 页，原件见 [1.pdf · 1–18](../origin/1.pdf#page=1)。

[软件的角色与本质](#s1-1)　·　[软件工程实践与误区](#s1-11)

<a id="s1-1"></a>

## 软件的角色与本质

<a id="p1-1"></a>

### [1·1](../origin/1.pdf#page=1)　第1章　软件和软件工程

<a id="p1-2"></a>

### [1·2](../origin/1.pdf#page=2)　软件角色的演化

In the early days: User ↔ Computer

<strong>Software</strong> = “Place a sequence of instructions together to get the computer to do something useful”.

In late 1950’s: User ↔<strong>Programmer</strong> ↔Computer

Computer became cheaper and more common.

High level languages were invented.

In early 1960’s: <strong>Hacker</strong> ≠ Cracker ≠<strong>Geek</strong>

Very few large software projects were done by some experts.

![软件角色的演化（1.pdf 第 2 页）](assets/s01-002.jpg)

<a id="p1-3"></a>

### [1·3](../origin/1.pdf#page=3)　软件角色的演化

Case 1. 美国IBM公司在1963年至1966年开发的IBM360机的操作系统。这一项目花了<strong>5000人-年</strong>的工作量，最多时有<strong>1000</strong>人投入开发工作，写出了近<strong>100万行</strong>源程序。据统计，这个操作系统每次发行的新版本都是从前一版本中找出1000个程序错误而修正的结果。

这个项目的负责人F. P. Brooks事后总结了他在组织开发过程中的沉痛教训时说：“…正像一只逃亡的野兽落到泥沼中做垂死的挣扎，越是挣扎，陷得越深，最后无法逃脱灭顶的灾难。…程序设计工作正像这样一个泥潭，…一批批程序员被迫在泥沼中拼命挣扎，…谁也没有料到问题竟会陷入这样的困境…”。

IBM360操作系统的历史教训成为软件开发项目的典型事例为人们所记取。而Brooks博士随后写出了软件工程领域的经典著作《人月神话》(The Mythical Man-Month)，至今畅销不衰。

<a id="p1-4"></a>

### [1·4](../origin/1.pdf#page=4)　1.1 软件的本质

软件 = 产品（information transformer） / 产品生产的载体（OS, network, tools）

The same questions are still asked today:

1. Why does it take so long to get software finished?
2. Why are development costs so high?
3. Why can’t we find all errors before we give the software to our customers?
4. Why do we spend so much time and effort maintaining existing programs?
5. Why do we continue to have difficulty in measuring progress as software is being developed and maintained?

<a id="p1-5"></a>

### [1·5](../origin/1.pdf#page=5)　什么是软件？

- 软件 是一组要素的集合
- 指令的集合 (计算机程序) ，通过执行这些指令可以满足预期的特征、功能和性能需求,
- 数据结构, 使得程序可以合理利用信息
- 软件描述信息（文档） ，用来描述程序操作和使用.

<a id="p1-6"></a>

### [1·6](../origin/1.pdf#page=6)　软件开发与编码

- 软件开发包括编码
- 目的不同
  - 编码是让计算机能理解和执行设计者意图
  - 软件开发是要满足用户需求，同时也满足自身利益
- 方法不同
  - 软件开发要通过实施软件过程，保证按时交付软件、控制质量和降低成本
  - 编码通过规范的程序设计，使程序能正确地理解和执行设计者的意图
- 参与者不同
  - 软件需要有团队的合作，要有适合团队特点的软件过程
  - 编码主要靠个人的经验和技巧

<a id="p1-7"></a>

### [1·7](../origin/1.pdf#page=7)　Wear vs. Deterioration

软件不会磨损，但会退化。由于副作用导致失效率提高。不存在软件备用构件。

虽然整个工业向着基于构件的构造模式发展，但大多数软件仍是根据实际顾客需求定制的。

![Wear vs. Deterioration（1.pdf 第 7 页）](assets/s01-007.jpg)

<a id="p1-8"></a>

### [1·8](../origin/1.pdf#page=8)　1.1.2 软件应用领域

- System software
- Application software
- Engineering/Scientific software
- Embedded software
- Product-line software
- Web-applications
- Artificial intelligence software

<a id="p1-9"></a>

### [1·9](../origin/1.pdf#page=9)　遗留软件

- legacy software
- 使用了很长时间，由于使用者不愿更换，仍然在使用的系统。
- 特点
  - 支持核心业务
  - 在使用过程中，不断地被改变
  - 质量差：设计难以扩展、代码费解、文档混乱
  - 对策：尽可能什么也不做。

<a id="p1-10"></a>

### [1·10](../origin/1.pdf#page=10)　软件演化

- 进行适应性变化，以满足新的计算环境或者技术需要
- 根据新的业务需求进行升级
- 扩展以具有与更多现代系统或数据库的协作能力
- 改建以适应多样化的网络环境

<a id="s1-11"></a>

## 软件工程实践与误区

<a id="p1-11"></a>

### [1·11](../origin/1.pdf#page=11)　软件工程

- 工程：将科学理论和知识应用于实践的科学。
- 软件工程
- 将系统化的、规范的、可量化的方法应用于软件的开发、运行和维护，即将工程化方法应用于软件
- 对上述方法的研究

<a id="p1-12"></a>

### [1·12](../origin/1.pdf#page=12)　软件工程实践

- 实践的精髓
  - 理解问题 (communication and analysis).
  - 计划解决方案 (modeling and software design).
  - 实施计划 (code generation).
  - 检查结果 (testing and quality assurance).

<a id="p1-13"></a>

### [1·13](../origin/1.pdf#page=13)　一般原则

- 1\. Provide value to the customer and the user
- 2\. KISS — Keep It Simple, Stupid!
- 3\. Maintain the product and project “vision”
- 4\. What you produce, others will consume
- 5\. Be open to the future
- 6\. Plan ahead for reuse
- 7\. Think!

<a id="p1-14"></a>

### [1·14](../origin/1.pdf#page=14)　Software Myths · Management myths

- Management myths
  - Myth: 我们已经有了一本写满软件开发标准和规程的宝典。它无所不包，囊括了我们可能问到的任何问题。
  - Reality: Does everybody care?
  - Myth: 如果我们未能按时完成计划，我们可以通过增加程序员人数而赶上进度。 1 + 1 <strong>&lt;&lt;</strong> 2
  - Reality: Software development is not a mechanistic process like manufacturing. In the words of Brooks, “adding people to a late software project makes it later.”
  - Myth: 如果我将一个软件外包给另一家公司，则我可以完全放手不管.
  - Reality: If you cannot manage your own people well, you will invariably struggle when you outsource.

<a id="p1-15"></a>

### [1·15](../origin/1.pdf#page=15)　Software Myths · Customer myths

- Customer myths

Myth: 有了对项目目标的大概了解，便足以开始编写程序，我们可以在之后的项目开发过程中逐步了解细节。

<a id="p1-16"></a>

### [1·16](../origin/1.pdf#page=16)　Software Myths · Customer myths

Myth: 虽然项目需求不断变更，但是因为软件是弹性的，因此可以很容易地适应变更。

Reality: The impact of change is shown by the figure.

![Software Myths · Customer myths（1.pdf 第 16 页）](assets/s01-016.jpg)

<a id="p1-17"></a>

### [1·17](../origin/1.pdf#page=17)　Software Myths · Practitioner’s myths

Myth: 当我们完成程序并将其交付使用之后，我们的任务就完成了。

Case. 某公园有一游船码头，负责人希望开发一游船管理系统，要求如下：当游客租船时，管理员输入 S 表示租船周期开始；当游客还船时，管理员输入 E 表示租船周期结束。一天结束时，要求系统打印出租船次数和平均租船时间。

- 新要求：输出一天中的最长租用时间。
- 新要求：将报告分上午和下午输出。
- 新要求：当通信线路出问题时，能从计算中删除一切不完整的租船信息。

Reality: 有人曾说过，对于编程来说，开始得越早，耗费的时间越长。

业界的一些数据显示，60%–80% 的工作耗费在软件首次交付顾客使用之后。

<a id="p1-18"></a>

### [1·18](../origin/1.pdf#page=18)　Software Myths · Practitioner’s myths

Managers : evaluate, track progress, ......

Programmers : communicate to each other

Myth: 直到程序开始运行，才能评估其质量。

Maintainers : <strong>VITAL!</strong>

Reality: Formal technical review is a kind of quality filter.

Myth: 对于一个成功的软件项目，可执行程序是惟一可交付的成果。

Reality: A working program is only one part of a software configuration that includes programs, documents, and data. <strong>Documentation</strong> forms the foundation for successful development and, more important, provides guidance for software support.

Myth: 软件工程将导致我们产生大量无用文档，并因此降低工作效率.

Reality: Software engineering is not about creating documents. It is about <strong>creating quality</strong>. Better quality leads to reduced rework. And reduced rework results in faster delivery times.

![Software Myths · Practitioner’s myths（1.pdf 第 18 页）](assets/s01-018.jpg)

---

[章节目录](README.md) · [复习提纲](../../finalexam/README.md) · [软件过程结构](02-process.md) →
