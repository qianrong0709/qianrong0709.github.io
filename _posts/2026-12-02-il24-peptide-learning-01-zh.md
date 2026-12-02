---
layout: blog-post
title: "多肽学习日志 01：读懂 IL-24，再谈短肽设计"
date: 2026-12-02 08:00:00 +0800
permalink: /zh/blog/il24-peptide-learning-01/
lang: zh
translation_key: il24-peptide-learning-01
blog_category: paper
series: "多肽学习日志"
excerpt: "用综述建立 IL-24 的整体认识，再读 Immunity 原始研究中的 Th17 负反馈，区分实验支持的功能依据与短肽设计设想。"
tags: ["多肽", "IL-24", "论文阅读", "学习日志"]
minimal_meta: true
author_profile: true
read_time: false
comments: false
share: false
related: false
analytics: false
---

我想尝试设计一条短肽，保留 IL-24 的部分功能。今天读的两篇论文分别介绍 IL-24 的生物学作用，以及它如何调节 Th17 细胞。

目前关注的目标是：**降低 Th17 细胞的 IL-17F 和 GM-CSF，同时保留细胞活性。** 论文证明了重组 IL-24 在特定体系中的作用，但还没有证明短肽能够重现这一效果。

## 1. 今天读的两篇论文，各自回答什么问题？

| 论文 | 类型与问题 | 这次阅读的用途 |
| --- | --- | --- |
| Zhong、Zhang 和 Chong，2022，*Interleukin-24 Immunobiology and Its Roles in Inflammatory Diseases* | 综述：IL-24 对不同细胞、不同炎症疾病有什么作用？ | 建立整体认识，避免把 IL-24 简化成单一的“抗炎分子”。 |
| Chong 等，2020，*The Cytokine IL-17A Limits Th17 Pathogenicity via a Negative Feedback Loop Driven by Autocrine Induction of IL-24* | 原始研究：IL-17A 能否通过诱导 IL-24，反过来限制 Th17 的致病反应？ | 看作者怎样一步步建立因果证据，为我们选择一个具体功能终点。 |

## 2. 先补几个必要的概念

| 名词 | 初学时可以怎样理解 |
| --- | --- |
| 肽、蛋白质 | 都由氨基酸残基连接而成。序列之外，折叠形状、化学修饰和所处环境也会影响功能；短肽与蛋白质之间没有适用于所有情境的固定长度分界。 |
| 细胞因子 | 细胞之间传递信息的一类蛋白。IL-24 就是一种细胞因子。 |
| 受体 | 细胞接收信号的分子装置。信号蛋白与受体结合后，才可能引发相应的细胞内变化。 |
| Th17 细胞 | 一类辅助性 T 细胞，常以产生 IL-17A 为特征，也能产生 IL-17F、GM-CSF 等分子。Th17 是细胞，IL-17A 是分子，两者不是同一个东西。 |
| 自分泌 | 细胞产生的信号反过来影响自身；与之相对，旁分泌主要影响附近其他细胞。 |
| NF-κB | 一组参与调控基因表达的转录因子。本文重点研究其中的 p65 如何帮助启动 IL-24 的表达。 |
| SOCS1、SOCS3 | 参与限制细胞因子信号的调节蛋白。可以先理解成细胞内的“信号制动部件”。 |
| EAU、EAE | 分别指实验性自身免疫性葡萄膜炎、实验性自身免疫性脑脊髓炎，是动物疾病模型；不能直接等同于人类疾病。 |

还有一个符号很常见：**WT** 指野生型，即这里作为比较基准的正常基因型；**Il17a−/−** 表示相应基因被敲除。图中的 **rIL-24** 则指实验中加入的重组 IL-24 蛋白。

## 3. 第一篇综述：IL-24 是什么，为什么不能只叫它“抗炎因子”？

### 3.1 它是有一定大小和结构的信号蛋白

IL-24 又称 MDA-7，属于 IL-10 家族。综述介绍，人 IL-24 前体有 206 个氨基酸残基，切除 51 个残基的信号肽后，成熟形式为 155 个残基。信号肽主要帮助蛋白进入分泌途径；它不是“留下来负责全部功能的短肽”。[Zhong 等，2022，p.1]

可以把蛋白的氨基酸序列想成一条会折叠的链。折叠以后，序列上相隔很远的部分可能在空间中靠在一起，共同形成工作表面。因此，**把蛋白剪短，既改变长度，也可能改变形状和接触方式**。

### 3.2 IL-24 的胞外信号需要两条受体链配合

综述介绍了两种受体组合：

- **IL-20RA + IL-20RB**，也称 I 型 IL-20 受体复合物。
- **IL-22RA1 + IL-20RB**，也称 II 型 IL-20 受体复合物。

读不同论文时，还会遇到 IL-20R1、IL-20R2、IL-22R1，它们分别对应这里的 IL-20RA、IL-20RB、IL-22RA1。两种组合都包含 IL-20RB。[Zhong 等，2022，pp.1–2、Fig.1]

<figure class="blog-figure">
  <a href="{{ '/images/blog/il24-peptide-learning-01/il24-original-figure1.png' | relative_url }}" target="_blank" rel="noopener" aria-label="查看原尺寸图片：综述原图1：IL-24 的两种受体复合物及细胞内信号示意"><img src="{{ '/images/blog/il24-peptide-learning-01/il24-original-figure1.png' | relative_url }}" alt="综述原图1：IL-24 的两种受体复合物及细胞内信号示意" width="1015" height="521" loading="lazy" /></a>
  <figcaption>图 1：Zhong 等，2022，Fig.1，CC BY 4.0。IL-24 的两种受体组合及下游信号；原图裁去周围正文。</figcaption>
</figure>

IL-24 需要与受体形成能传递信号的复合物。对短肽设计来说，**能结合一条受体链，并不等于能激活整个受体系统。**

### 3.3 同一个 IL-24，在不同地方可能产生不同结果

综述并没有给出“IL-24 越多越好”的结论。它描述的是一个依赖细胞类型和疾病环境的调节分子。

| 环境 | 综述中看到的现象 | 应当保留的限定 |
| --- | --- | --- |
| 银屑病、部分过敏性皮肤炎症 | IL-24 可以参与上皮细胞的促炎反应。 | 在这些环境下，增强 IL-24 信号未必有益。 |
| 类风湿关节炎 | 患者相关组织中表达升高，涉及炎症细胞募集。 | 部分动物研究阻断的是共享受体通路，不能把结果全部归到 IL-24。 |
| 炎症性肠病 | 既有上皮保护、黏液相关结果，也有组织重塑及共享受体通路促病证据。 | 不能概括为“IL-24 已被证明能够治疗肠炎”。 |
| Th17 相关的神经炎症、眼部炎症模型 | IL-24 可以限制部分致病性 Th17 反应。 | 关键证据来自细胞和动物；下面重点读这部分。 |
| 肝损伤与纤维化 | 有小鼠研究支持保护作用。 | 不能直接外推为人体治疗效果，也不能推广到所有器官的纤维化。 |
| 系统性红斑狼疮 | 人体血清 IL-24 的关联结果不一致。 | 目前这篇综述不能给出统一结论。 |

*来源：Zhong 等，2022，§3.1–3.8，pp.5–7。*

在细胞层面，综述还讨论了 B 细胞的增殖与分化、特定妊娠环境中的 NK 细胞调节、巨噬细胞状态等。它们说明 IL-24 的影响范围很广，但不能合并成“全面提高免疫力”。例如，IL-24 与 IL-4 协同促进某种 M2 巨噬细胞程序，不等于对疾病一定有益：综述引用的肺纤维化研究恰恰发现，缺失 IL-24 能保护小鼠。[Zhong 等，2022，§2.2–2.4；[S4 原始研究](https://pmc.ncbi.nlm.nih.gov/articles/PMC8027679/)]

## 4. 第二篇论文：为什么去掉一个“促炎分子”，疾病却没有明显减轻？

Th17 细胞会产生 IL-17A，而 IL-17A 在很多情境中能促进炎症。直觉上，去掉 IL-17A，Th17 造成的疾病应该减轻。但作者在特定小鼠葡萄膜炎模型中发现：**缺少 IL-17A 的 Th17 细胞仍然能够造成疾病，同时产生了更多 IL-17F 和 GM-CSF。**[Chong 等，2020，Figs.1–2，pp.385–388]

作者提出并逐步验证了另一层关系：IL-17A 除了作用于其他组织，也可以反过来作用于 Th17 自身，诱导 IL-24，限制其中一部分炎症程序。失去 IL-17A，可能同时失去这条调节通路。

这不意味着 IL-17A 变成了普遍有益的分子，也不能据此否定它在其他疾病中的促炎作用。论文解释的是**特定细胞和模型中的双重作用**。

## 5. 按实验问题读懂 Figures 1–7

### 第一步：先确认现象确实存在（Fig.1）

作者比较有、无 IL-17A 的小鼠及其 Th17 细胞。除了观察自发性眼部炎症，还把培养后的细胞转移到受体小鼠中，比较它们的致病能力。

结果是：缺少 IL-17A 并没有明显消除这套模型中的疾病，而 IL-17F 和 GM-CSF 等输出升高。它说明“没有 IL-17A”与“没有致病能力”不是同一件事。[Chong 等，2020，Fig.1，p.386]

<figure class="blog-figure">
  <a href="{{ '/images/blog/il24-peptide-learning-01/immunity-figure1.webp' | relative_url }}" target="_blank" rel="noopener" aria-label="查看原尺寸图片：IL-17A 缺失小鼠的眼部炎症和 Th17 细胞因子"><img src="{{ '/images/blog/il24-peptide-learning-01/immunity-figure1.webp' | relative_url }}" alt="IL-17A 缺失小鼠的眼部炎症和 Th17 细胞因子" width="1620" height="1920" loading="lazy" /></a>
  <figcaption>图 2：Chong 等，2020，Fig.1A–D。先看 A、B 的疾病评分：这些比较中未检测到缺失 IL-17A 显著减轻病情；再看 C、D 的细胞因子变化。每项差异是否显著，应按各面板的标记判断。</figcaption>
</figure>

### 第二步：调节能不能发生在 T 细胞自身？（Fig.2）

作者进一步研究分离的初始 T 细胞，让它们向 Th17 状态分化。即使没有其他细胞参与培养，也能看到类似变化。

研究同时检测到 IL-17A 的受体链 IL-17RA、IL-17RC。受体阻断实验，尤其是针对 IL-17RA 的结果，以及向缺少 IL-17A 的培养体系补回 IL-17A 的实验，共同支持 IL-17A 能反馈到 Th17 细胞的解释。[Chong 等，2020，Fig.2，pp.387–388]

注意：**这里测的是 IL-17A 的受体，不是 IL-24 的受体。** 两套受体的名字很像，却不能互换。

### 第三步：找出中间的调节分子 IL-24（Fig.3）

作者用 RNA 测序比较两组 Th17 的基因表达，选择 IL-24 继续验证。正常 Th17 可以产生 IL-24；缺少或阻断 IL-17A 后，IL-24 的表达降低。这种关联也在进入眼组织的 T 细胞中得到支持。[Chong 等，2020，Fig.3，p.389]

但到这一步，IL-24 还只是一个很有希望的候选。一起变化不代表它负责调节，所以作者继续做“去掉”和“加回”的实验。

<figure class="blog-figure">
  <a href="{{ '/images/blog/il24-peptide-learning-01/immunity-figure3.webp' | relative_url }}" target="_blank" rel="noopener" aria-label="查看原尺寸图片：RNA 测序与 IL-24 表达验证"><img src="{{ '/images/blog/il24-peptide-learning-01/immunity-figure3.webp' | relative_url }}" alt="RNA 测序与 IL-24 表达验证" width="1260" height="1675" loading="lazy" /></a>
  <figcaption>图 3：Chong 等，2020，Fig.3A–E。A 从基因表达差异中找到 IL-24；B–D 用 RNA、蛋白检测和受体阻断继续验证；E 检查眼组织中的 T 细胞。这一步确定 IL-24 是候选调节分子，功能作用由后续实验检验。</figcaption>
</figure>

### 第四步：IL-24 是否真的影响功能？（Fig.4）

作者向缺少 IL-17A 的 Th17 培养体系加入重组 IL-24，看到 IL-17F 和 GM-CSF 的升高得到抑制。反过来，中和 IL-24、敲除它，或用 siRNA 降低它的表达，又能使这些输出升高。[Chong 等，2020，Fig.4A–C、F，pp.388–391]

<figure class="blog-figure">
  <a href="{{ '/images/blog/il24-peptide-learning-01/immunity-figure4a.png' | relative_url }}" target="_blank" rel="noopener" aria-label="查看原尺寸图片：原始研究图4A：补充重组 IL-24 后，IL-17F 和 GM-CSF 阳性细胞比例下降"><img src="{{ '/images/blog/il24-peptide-learning-01/immunity-figure4a.png' | relative_url }}" alt="原始研究图4A：补充重组 IL-24 后，IL-17F 和 GM-CSF 阳性细胞比例下降" width="367" height="294" loading="lazy" /></a>
  <figcaption>图 4：Chong 等，2020，Fig.4A 右侧。依次为野生型、IL-17A 缺失、缺失后补充 IL-24。纵轴为细胞因子阳性细胞比例；补充 IL-24 后，两项读数下降。误差线为 SEM。</figcaption>
</figure>

接下来，作者把问题带到动物体内。降低转移细胞中的 IL-24，疾病更严重；给接受 IL-17A 缺失 Th17 细胞的受体小鼠补充重组 IL-24，则降低了疾病评分。[Chong 等，2020，Fig.4G–H]

<figure class="blog-figure">
  <a href="{{ '/images/blog/il24-peptide-learning-01/immunity-figure4gh.png' | relative_url }}" target="_blank" rel="noopener" aria-label="查看原尺寸图片：原始研究图4G和4H：降低细胞内 IL-24 表达与补充重组蛋白的动物实验"><img src="{{ '/images/blog/il24-peptide-learning-01/immunity-figure4gh.png' | relative_url }}" alt="原始研究图4G和4H：降低细胞内 IL-24 表达与补充重组蛋白的动物实验" width="374" height="566" loading="lazy" /></a>
  <figcaption>图 5：Chong 等，2020，Fig.4G–H。G：降低转移细胞中的 IL-24，病情加重；H：补充重组 IL-24，疾病评分下降。两图为独立实验，每组至少 7 只小鼠，误差线为 SEM。</figcaption>
</figure>

**这里加的是重组 IL-24 蛋白，不是作者设计出来的短肽。** 方法中也出现 IRBP、MOG 等抗原肽，它们用于建立相关模型或刺激细胞，并不是 IL-24 的短肽替代物。[Chong 等，2020，STAR Methods，e1–e4]

这组“减少它会怎样、加回它又怎样”的互补实验，比单纯发现表达相关更有说服力。但它仍然不能回答哪一段 IL-24 序列足以保留功能。

### 第五步：IL-17A 怎样启动 IL-24？（Figs.5–6）

Fig.5 显示 IL-17A 刺激可激活 NF-κB 信号，并使 p65 进入细胞核。Fig.6 再往前走：作者检测 p65 与 Il24 启动子区域的结合，并使用报告基因及结合位点突变，检验这些位点是否参与启动基因表达。[Chong 等，2020，Figs.5–6，pp.391–393]

“启动子”可以理解为基因表达的控制区域，“报告基因”则像一个帮助观察控制区域是否工作的读数装置。这两幅图把“IL-17A 和 IL-24 一起变化”推进到“存在一条可检验的调控路径”。

<figure class="blog-figure">
  <a href="{{ '/images/blog/il24-peptide-learning-01/immunity-figure5.webp' | relative_url }}" target="_blank" rel="noopener" aria-label="查看原尺寸图片：IL-17A 诱导 NF-κB 活化和 p65 核转位"><img src="{{ '/images/blog/il24-peptide-learning-01/immunity-figure5.webp' | relative_url }}" alt="IL-17A 诱导 NF-κB 活化和 p65 核转位" width="1615" height="2205" loading="lazy" /></a>
  <figcaption>图 6：Chong 等，2020，Fig.5A–D。A 比较不同信号通路抑制后的 IL-24 输出；B–D 检测 p65 活化及其进入细胞核。这里研究的是 IL-17A 如何启动信号。</figcaption>
</figure>

<figure class="blog-figure">
  <a href="{{ '/images/blog/il24-peptide-learning-01/immunity-figure6.webp' | relative_url }}" target="_blank" rel="noopener" aria-label="查看原尺寸图片：p65 与 Il24 启动子的结合及报告基因实验"><img src="{{ '/images/blog/il24-peptide-learning-01/immunity-figure6.webp' | relative_url }}" alt="p65 与 Il24 启动子的结合及报告基因实验" width="1555" height="1615" loading="lazy" /></a>
  <figcaption>图 7：Chong 等，2020，Fig.6A–D。A 标出预测结合位点，B 检测 p65 与启动子区域的结合，C、D 比较启动子报告活性。Nfkb1、Nfkb2 在此是两个位点的标签；改变位点会影响报告活性。</figcaption>
</figure>

### 第六步：在人来源的细胞里也能看到吗？（Fig.7）

作者从健康供者获得初始 CD4 T 细胞，在体外诱导 Th17。阻断 IL-17A 后，IL-24 减少，IL-17F 和 GM-CSF 增多；补入重组 IL-24 后，后两者的升高得到抑制。[Chong 等，2020，Fig.7，pp.391、394]

<figure class="blog-figure">
  <a href="{{ '/images/blog/il24-peptide-learning-01/immunity-figure7.png' | relative_url }}" target="_blank" rel="noopener" aria-label="查看原尺寸图片：原始研究图7：健康供者来源细胞中的 IL-17A–IL-24 调节现象"><img src="{{ '/images/blog/il24-peptide-learning-01/immunity-figure7.png' | relative_url }}" alt="原始研究图7：健康供者来源细胞中的 IL-17A–IL-24 调节现象" width="836" height="1200" loading="lazy" /></a>
  <figcaption>图 8：Chong 等，2020，Fig.7A–F。C、D：阻断 IL-17A 后，炎症输出升高、IL-24 减少；E：补充 IL-24 后输出下降；F：IL-17A 本身未显著下降。各实验样本数不同：A/C 为 4，B/E 为 5，F 为 6，D 的蛋白和 RNA 测定分别为 6、8。</figcaption>
</figure>

人源细胞结果增强了这条机制与人的关联。**但健康供者细胞的体外实验，仍然不是患者治疗试验。**

## 6. 把证据连成一张图，同时保留尚未解决的问题

<figure class="blog-figure">
  <a href="{{ '/images/blog/il24-peptide-learning-01/th17-loop.svg' | relative_url }}" target="_blank" rel="noopener" aria-label="查看原尺寸图片：IL-17A、IL-24 与 Th17 输出之间的调节关系，包含证据边界"><img src="{{ '/images/blog/il24-peptide-learning-01/th17-loop.svg' | relative_url }}" alt="IL-17A、IL-24 与 Th17 输出之间的调节关系，包含证据边界" width="1000" height="910" loading="lazy" /></a>
  <figcaption>图 9：根据原始研究 Figs.2–6 绘制。箭头表示调控方向；IL-24 到 SOCS 的虚线表示功能联系，中间机制仍需进一步明确。</figcaption>
</figure>

**第一，主要被压低的是 IL-17F 和 GM-CSF，不能顺手改写成“IL-24 抑制 IL-17A”。** 论文中，IL-17A 是这条回路的上游诱导信号；人源细胞 Fig.7F 未见补充 IL-24 显著降低 IL-17A。体内还会有更多间接因素，不能把体外结论无限推广。[Chong 等，2020，pp.391、394]

**第二，SOCS1 和 SOCS3 的证据并不完全相同。** 作者的干扰实验支持它们参与调节，但 Fig.4D 中补充 IL-24 恢复的是 Socs3 表达，并未同样恢复 Socs1。因此，准确的概括是“功能抑制涉及 SOCS1/SOCS3”，而不是“每个实验都证明 IL-24 同时上调两者”。[Chong 等，2020，Fig.4D–E]

**第三，胞外受体路线尚不是全部细节都已确定。** 文章讨论提到，研究中的 Th17 表达 IL-20R1、IL-20R2，未检出另一组合中的 IL-22R1。但受体表达不等于功能必需：本文尚未通过阻断或敲除 IL-20RA／IL-20RB，直接证明 IL-24 的这项抑制作用依赖它们。外加 IL-24 能产生效应，支持胞外路线的相关性；但作者仍保留回路部分发生于细胞内的可能，也没有在这项工作中穷尽旁分泌的贡献。[Chong 等，2020，Discussion，pp.391、393]

作者还指出：缺少适用背景的 T 细胞特异性 IL-17RA 条件敲除模型，未进一步分析微生物群，IL-22 检测也不完整。[Chong 等，2020，p.395]

## 7. 两篇合起来，对“IL-24 样短肽”到底有什么帮助？

第一篇提醒我：IL-24 有多种作用，不能只选对自己有利的那一种来描述。第二篇则提供了一个足够具体、可以继续研究的功能：**在某些 Th17 条件下，限制 IL-17F 和 GM-CSF 输出。**

这个功能比“做一个和 IL-24 一样的分子”清楚得多，但它与抗肿瘤作用是不同的问题。第二篇论文研究的是免疫调节，不能用来证明候选短肽具有抗肿瘤活性。如果最终目的是抗肿瘤，需要另选对应的原始研究、细胞模型和评价指标。

### “一样”至少有三种含义

| 我们说的“一样” | 实际需要证明什么 | 单靠什么还不够 |
| --- | --- | --- |
| 结合对象一样 | 候选分子与相关 IL-24 受体发生可信的相互作用。 | 对接分数高、预测结构看起来合理。 |
| 信号机制相似 | 候选分子在适当细胞中产生预期信号，并有证据支持相应受体依赖性。 | 只证明能够结合某一条受体链。 |
| 最终表型相似 | 在限定条件下，候选分子重现目标效应，例如降低 IL-17F、GM-CSF。 | 只看到一个终点下降，而没有排除细胞死亡或普遍功能受损。 |

这三层可以相互支持，却不能替代彼此。产生相似表型的肽，可能走的是另一条通路；结合相同受体的肽，也可能阻断信号，或者没有明显功能。

### 为什么不能直接从 IL-24 上剪一段？

可以把完整蛋白想成一个有多个接触面的零件。截下一小块后，可能仍保留部分接触残基，却失去原本的形状、另一处接触面，或者使受体以不合适的方式排列。

已有 IL-24 与两条受体链的三元复合物结构可供进一步阅读，例如 2018 年报道的 6DF3。但它属于 **IL-22RA1 + IL-20RB 的 II 型复合物**，而第二篇论文中研究的 Th17 受体表达线索指向 I 型组合。它能提供结构认识，不能直接当成已经选定的 Th17 设计靶点。[[S1 结构研究](https://pmc.ncbi.nlm.nih.gov/articles/PMC6143405/)；Chong 等，2020，Discussion]

<figure class="blog-figure">
  <a href="{{ '/images/blog/il24-peptide-learning-01/receptor-context.svg' | relative_url }}" target="_blank" rel="noopener" aria-label="查看原尺寸图片：IL-24 的 I 型与 II 型受体及其证据来源"><img src="{{ '/images/blog/il24-peptide-learning-01/receptor-context.svg' | relative_url }}" alt="IL-24 的 I 型与 II 型受体及其证据来源" width="560" height="1140" loading="lazy" /></a>
  <figcaption>图 10：受体组成示意：两种组合共享 IL-20RB；Th17 论文检测到 I 型亚基，而 6DF3 描述 II 型复合物。图中形状不代表真实三维结构。依据 Zhong 等（2022）、Chong 等（2020）及 Lubkowski 等（2018）。</figcaption>
</figure>

## 8. 有人研究过 IL-24 的短片段吗？有，但还不能接上这条证据链

以下是为理解设计可行性补查的原始研究，**不属于今天两篇主文已经验证的结果**。

| 片段 | 原研究做了什么 | 对我们目前的问题意味着什么 |
| --- | --- | --- |
| M1：人 IL-24 前体第 76–105 位，30 个残基 | Ma 等化学合成这段肽，在部分肿瘤细胞中研究活力变化和抗体阻断效应。 | 有“短片段值得研究”的先例；没有证明它能重现 Th17 的 IL-17F／GM-CSF 调节，也未建立完整的受体激动证据。 |
| M4：第 104–206 位，103 个残基 | Gupta 等 2006 年研究细胞内表达的截短构建体，涉及内质网、BiP/GRP78 和肿瘤细胞效应。 | 这是另一种长度、递送方式和机制背景；不能据此推断外加一条很短的肽就能模拟 IL-24 的胞外功能。 |

*来源：[S2，M1 原始研究](https://www.spandidos-publications.com/10.3892/or.2014.3589)、[S3，M4 原始研究](https://doi.org/10.1158/0008-5472.CAN-06-0577)。编号均按人 IL-24 前体计算。M4 后续另有融合蛋白研究；此处只描述 2006 年论文的实验语境。*

这两条线索可以放进后续阅读清单，但不能预先当作我们所需免疫调节功能的阳性对照。**抗肿瘤细胞活力变化、IL-24 受体激动、Th17 调节，是三件需要分别证明的事。**

## 9. 如果继续这个想法，下一步先弄清什么？

**先写清功能目标。** 假如沿着第二篇论文继续，可以暂写成：“希望一个较小分子在选定的 Th17 体系中降低 IL-17F、GM-CSF，同时保留细胞的基本活性。”具体疾病用途、人或鼠的模型，以及期望的作用范围，还需要另行确定。

**再确认参考体系。** 有活性的、与目标物种匹配的重组 IL-24 应能在选定条件下给出可重复的参考效应。如果参考蛋白本身都没有预期反应，候选短肽的阴性结果就难以解释。这里首先要建立功能标尺，而不是先追求最短序列。

**然后梳理受体和结构依据。** 查清细胞表达哪些受体、哪些证据支持它们参与目标效应，再寻找相关复合物结构、接触残基和已报道片段。若功能需要大面积或多处界面，约束构象、较大肽或小型蛋白支架也可能成为备选；长度应由证据逐渐收缩。

**最后才是生成与筛选候选。** AI 可以帮助提出序列、评估可能的结构和理化性质，但计算预测不能替代功能验证。即使候选降低了细胞因子读数，也要区分真正的调节与细胞数量减少、活性受损等原因，并进一步检验机制。

<figure class="blog-figure">
  <a href="{{ '/images/blog/il24-peptide-learning-01/peptide-evidence.svg' | relative_url }}" target="_blank" rel="noopener" aria-label="查看原尺寸图片：短肽的稳定性、受体结合、激活、细胞效应和模型结果"><img src="{{ '/images/blog/il24-peptide-learning-01/peptide-evidence.svg' | relative_url }}" alt="短肽的稳定性、受体结合、激活、细胞效应和模型结果" width="560" height="1440" loading="lazy" /></a>
  <figcaption>图 11：沿受体介导路线探索短肽时，需要分别检验稳定性、结合、激活及功能效应。箭头表示验证次序，不表示前一步成功就能保证后一步成功。</figcaption>
</figure>

## 原文与延伸阅读

- **R｜综述。** Zhong Y, Zhang X, Chong W. *Interleukin-24 Immunobiology and Its Roles in Inflammatory Diseases*. International Journal of Molecular Sciences. 2022;23:627. [DOI：10.3390/ijms23020627](https://doi.org/10.3390/ijms23020627)。
- **P｜原始研究。** Chong WP, et al. *The Cytokine IL-17A Limits Th17 Pathogenicity via a Negative Feedback Loop Driven by Autocrine Induction of IL-24*. Immunity. 2020;53:384–397.e5. [DOI：10.1016/j.immuni.2020.06.022](https://doi.org/10.1016/j.immuni.2020.06.022)。
- **S1｜结构补充。** Lubkowski J, et al. *Crystal Structure of the Labile Complex of IL-24 with the Extracellular Domains of IL-22R1 and IL-20R2*. Journal of Immunology. 2018;201:2082–2093. [原始研究全文](https://pmc.ncbi.nlm.nih.gov/articles/PMC6143405/)；[结构 6DF3](https://www.rcsb.org/structure/6DF3)。
- **S2｜M1 片段。** Ma Q, et al. *A novel human interleukin-24 peptide created by computer-guided design contributes to suppression of proliferation in esophageal squamous cell carcinoma Eca-109 cells*. Oncology Reports. 2015;33:193–200，2014 年在线发表。[原始研究，DOI：10.3892/or.2014.3589](https://www.spandidos-publications.com/10.3892/or.2014.3589)。
- **S3｜M4 构建体。** Gupta P, et al. *BiP/GRP78 Is an Intracellular Target for MDA-7/IL-24 Induction of Cancer-Specific Apoptosis*. Cancer Research. 2006;66:8182–8191。[DOI：10.1158/0008-5472.CAN-06-0577](https://doi.org/10.1158/0008-5472.CAN-06-0577)。
- **S4｜肺纤维化的情境差异。** Rao LZ, et al. *IL-24 deficiency protects mice against bleomycin-induced pulmonary fibrosis by repressing IL-4-induced M2 program in macrophages*. Cell Death & Differentiation. 2021;28:1270–1283。[原始研究全文](https://pmc.ncbi.nlm.nih.gov/articles/PMC8027679/)。
