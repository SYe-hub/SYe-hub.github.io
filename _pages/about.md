---
permalink: /
title: ""
excerpt: ""
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

{% if site.google_scholar_stats_use_cdn %}
{% assign gsDataBaseUrl = "https://cdn.jsdelivr.net/gh/" | append: site.repository | append: "@" %}
{% else %}
{% assign gsDataBaseUrl = "https://raw.githubusercontent.com/" | append: site.repository | append: "/" %}
{% endif %}
{% assign url = gsDataBaseUrl | append: "google-scholar-stats/gs_data_shieldsio.json" %}

<div style="text-align: justify;">
<span class='anchor' id='about-me'></span>
I am currently a postdoctoral researcher at Tsinghua University and a fellow of the <a href="https://mp.weixin.qq.com/s/Vg4eWDBCEsrOcErfIuMkIw" title=""> Macao Young Scholars Program </a> （国家级博士后项目）, conducting my research at Great Bay University and Macau University of Science and Technology, advised by Prof. <a href="https://www.sigs.tsinghua.edu.cn/xst/main.htm" title=""> Shutao Xia</a>, Prof. <a href="https://zitong-yu.github.io/yzt/" title=""> Zitong Yu</a>, and Prof. <a href="https://www.must.edu.mo/cn/sgs/1038-academic/fi/stall-intro/12020-liang-yanyan" title=""> Yanyan Liang</a>. I received my Ph.D. in 2024 from Huazhong University of Science and Technology (HUST), advised by Prof. <a href="http://bmal.hust.edu.cn/info/1005/1091.htm" title=""> Xinge You</a> and worked closely Prof. <a href="https://www.comp.hkbu.edu.hk/~ymc/" title=""> Yiu-ming Cheung</a>.
I have published over 30 peer-reviewed papers, most of which appear in top-tier journals and conferences, such as TPAMI, IJCV, and ACL, ACM MM. 
</div>


<div style="text-align: justify;">

<p>
My research interests span multiple areas of <strong>Subtle Visual Computing</strong>, including <strong>Multimodal Large Language Models</strong>, <strong>Air-Ground Collaborative Perception</strong>, and <strong>AI4Science</strong>:
</p>

<ul>
<li style="margin-bottom: 12px;">
<strong>MLLMs:</strong> Integrate information from vision, language, and other modalities, with a focus on fine-grained multimodal understanding, the perception and representation of low-observability visual evidence, efficient adaptation and reuse of vision foundation models, and trustworthy multimodal intelligent systems.
</li>

<li style="margin-bottom: 12px;">
<strong>Air-Ground Collaborative Perception:</strong> Investigate collaborative perception and intelligent understanding across ground, low-altitude aerial, and remote sensing platforms, with an emphasis on information complementarity across heterogeneous viewpoints. Research also focuses on 3D motion understanding, trajectory prediction, and intention reasoning under complex environments and partial observability.
</li>

<li>
<strong>AI4Science:</strong> Leverage artificial intelligence to address complex scientific problems, with a focus on early cancer screening and recognition based on odor molecules and volatile organic compound (VOC) fingerprints, as well as interdisciplinary AI applications in life sciences and materials science.
</li>
</ul>

</div>


<!--  -->

<div style="text-align: justify; color: #FF6347;">
I am recruiting Research Assistants (Excellent master's students) and Remote collaborators to work together on interesting research. For prospective collaborators, please email me your CV and research plan.
</div>



<a onclick="toggleList()" id="more">中文简介</a>

<div id="hiddenList" style="display:none;">
  {% capture hidden_list %}
叶硕，大湾区大学助理研究员、清华大学在站博士后，澳门青年学者，华中科技大学工学博士。主要从事微视觉计算方面研究，迄今以第一/通信作者在 IEEE TPAMI、TMM、TNNLS、TCSVT等国际期刊发表论文二十余篇。共同组织CVPR 2026微视觉计算Workshop；参与主编“十四五”国家重点出版丛书：图像图形智能处理理论与技术前沿系列丛书《视觉计算：微视觉计算场景与应用》；获广东省图象图形学会自然科学一等奖(序2)；曾获2024年中国国际大学生创新大赛国赛二等奖，主持中央高校基本科研业务费项目1项。CSIG生物特征识别专委会委员，CCF东莞委员，GDSIG情感计算专委会委员。
  {% endcapture %}
  {{ hidden_list | markdownify }}
</div>

<a onclick="toggleList()" id="less" style="display:none;">
  English Personal Profile
</a>

<style>
#hiddenList {
    text-align: justify;
    text-justify: inter-ideograph;
    line-height: 1.8;
}

#hiddenList p {
    text-align: justify;
    text-justify: inter-ideograph;
    margin-top: 8px;
    margin-bottom: 8px;
}
</style>

<script>
function toggleList() {
    var list = document.getElementById('hiddenList');
    list.style.display = list.style.display === 'none' ? 'block' : 'none';

    var button = document.getElementById('more');
    button.style.display = button.style.display === 'none' ? 'block' : 'none';

    var buttonLess = document.getElementById('less');
    buttonLess.style.display = buttonLess.style.display === 'none' ? 'block' : 'none';
}
</script>



<h2 >News</h2>

- [2026.09] &nbsp; Honored to be selected for the <a href="https://mp.weixin.qq.com/s/hGhJaAWGMeGWXB6UqrhBwA" title=""> **Macao Young Scholars Program** </a>. Grateful for everyone's support.
- [2026.07] &nbsp; One paper is accepted by **ACM MM 2026**, and one paper on emotion recognition is accepted by **TAFFC**.
- [2026.07] &nbsp; Awarded as <a href="https://mp.weixin.qq.com/s/yFI_aSeFASqC3xKK3wtZig?from=groupmessage&scene=1&subscene=10000&sessionid=1783299703&clicktime=1783308956&enterid=1783308956&ascene=1&fasttmpl_type=0&fasttmpl_fullversion=8329678-zh_CN-zip&fasttmpl_flag=0&realreporttime=1783308956938" title=""> 2026 GDSIG Natural Science Award First Prize </a> (广东省图象图形学会自然科学一等奖).
- [2026.06] &nbsp; Two papers are accepted by **ECCV 2026**, and one paper on audio-visual learning is accepted by **TCSVT**.
- [2026.04] &nbsp; One paper on audio-visual learning is accepted by **ACL'26** (main), congrating to Jiayu.
- [2026.03] &nbsp; One paper on fine-grained visual categorization is accepted to **IEEE TPAMI**, thanks to all co-authors.
- [2026.01] &nbsp; We organize the <a href="https://sites.google.com/view/svc-cvpr26" title=""> 2nd Workshop and Challenge on Subtle Visual Computing (SVC)</a>
 @ CVPR 2026. Welcome to participate!
- [2025.12] &nbsp; One paper on fine-grained visual categorization is accepted to **TMM**, congrating to Qiaoqi.
- [2025.11] &nbsp; Two papers are accepted to **MIR**.
- [2025.08] &nbsp; One paper on fine-grained image retrieval is accepted to **KBS**, congrating to Yuetian.


<a onclick="toggleList()" id='more'>Show more</a >
<div id="hiddenList" style="display:none;">
  {% capture hidden_list %}
- [2025.07] &nbsp; One paper on image retrieval is accepted to **IEEE TNNLS**.
- [2025.03] &nbsp; One paper on fine-grained visual categorization is accepted to **Pattern Recognition**.
- [2025.01] &nbsp; One paper on fine-grained image retrieval is accepted to **Neurocomputing**.
- [2024.09] &nbsp; Successfully completed a research project funded by the FRFCU.
- [2024.07] &nbsp; One paper on few-shot learning is accepted to **ACM MM'24**. 
- [2024.06] &nbsp; One paper on few-shot learning is accepted to **IEEE TETCI**. 
- [2024.04] &nbsp; One paper on model compression is accepted to **IEEE TNNLS**. 
- [2024.04] &nbsp; One paper on information bottleneck is accepted to **IVC**.

  {% endcapture %}
  {{ hidden_list | markdownify }}
</div>
<a onclick="toggleList()" id='less' style='display:none;'>Show less</a >
<script>
function toggleList() {
    var list = document.getElementById('hiddenList');
    list.style.display = list.style.display === 'none' ? 'block' : 'none';
    var button = document.getElementById('more');
    button.style.display = button.style.display === 'none' ? 'block' : 'none';
    var buttom_less = document.getElementById('less');
    buttom_less.style.display = buttom_less.style.display === 'none' ? 'block' : 'none';
}
</script>

<h2 >Book & Book Chapter</h2>
<div class="paper-box" style="display: flex; align-items: center; gap: 30px;">

<div class="paper-box-image" style="flex: 0 0 150px; max-width: 150px; padding: 0;">
    <div>
        <div class="badge">视觉计算</div>
        <img src="images/paper/Book_微视觉计算.jpg" alt="sym" style="width: 70%;">
    </div>
</div>

<div class="paper-box-text" style="flex: 1; max-width: none; padding-left: 0;" markdown="1">

《视觉计算：微视觉计算场景与应用》. 余梓彤, **叶硕**，操晓春 <br>
（获国家出版基金项目、“十四五”国家重点图书出版规划项目. 2026. ）

</div>
</div>

<h2 >Selected Publications</h2>
(* indicates equal contribution, # indicates correspondence)

<!-- paper TPAMI-->
<div class='paper-box'><div class='paper-box-image'><div><div class="badge">TPAMI 2026</div><img src='images/paper/TPAMI-CDLT.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">>

[Concept Drift and Long-Tailed Distribution in Fine-Grained Visual Categorization: Benchmark and Method](https://ieeexplore.ieee.org/abstract/document/11440120)

**S Ye**, S.M. Chen#, R.X. Wang, T.X. Wu, S. Khan, F.S. Khan and S. Ling. IEEE Transactions on Pattern Analysis and Machine Intelligence. (<strong>TPAMI</strong>). 2026. <span style="color: orange;">（SCI, IF=20.396, CCF Rank-A）<a href="https://github.com/SYe-hub/CDLT" style="color: green;">[Dataset]</a>

<!--[**Project**](https://scholar.google.com/citations?view_op=view_citation&hl=zh-CN&user=DhtAFkwAAAAJ&citation_for_view=DhtAFkwAAAAJ:ALROH1vI_8AC) <strong><span class='show_paper_citations' data='DhtAFkwAAAAJ:ALROH1vI_8AC'></span></strong>-->
</div>
</div>


<!-- paper TAFFC-->
<div class='paper-box'><div class='paper-box-image'><div><div class="badge">TAFFC 2026</div><img src='images/paper/TAC-CiMEU.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">>

[CiMEU: Culture-Independent Multimodal Emotion Recognition via Disentangled Representation Learning](https://www.sciencedirect.com/science/article/abs/pii/S003132032500278X?via%3Dihub)

**Shuo Ye**, Min Li, Xun Lin, Jiayu Zhang, Weicheng Xie, Dan Guo, Fei Ma, Shutao Xia, Zitong Yu#. IEEE Transactions on Affective Computing (<strong>TAFFC</strong>). 2026. <span style="color: orange;">（SCI, IF=11.297, CCF Rank-B）

<!--[**Project**](https://scholar.google.com/citations?view_op=view_citation&hl=zh-CN&user=DhtAFkwAAAAJ&citation_for_view=DhtAFkwAAAAJ:ALROH1vI_8AC) <strong><span class='show_paper_citations' data='DhtAFkwAAAAJ:ALROH1vI_8AC'></span></strong>-->
</div>
</div>

<!-- paper TCSVT-->
<div class='paper-box'><div class='paper-box-image'><div><div class="badge">TCSVT 2023</div><img src='images/paper/TCSVT.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[The Image Data and Backbone in Weakly Supervised Fine-Grained Visual Categorization: A Revisit and Further Thinking](https://ieeexplore.ieee.org/abstract/document/10147290)

**Shuo Ye**, Y. Wang, Q.M. Peng #, X.G. You and CL.P. Chen. IEEE Transactions on Circuits and Systems for Video Technology (<strong>TCSVT</strong>). 2023, 34(1): 2-16.  <span style="color: orange;">（SCI, IF=8.4, CCF Rank-B）

</div>
</div>

<!-- paper TNNLS-->
<div class='paper-box'><div class='paper-box-image'><div><div class="badge">TNNLS 2022</div><img src='images/paper/DSE.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[Discriminative Suprasphere Embedding for Fine-Grained Visual Categorization](https://ieeexplore.ieee.org/document/9893744)

**Shuo Ye**, Q.M. Peng #, W.J. Sun, J.M. Xu, Y. Wang, X.G. You and Y.M. Cheung. IEEE Transactions on Neural Networks and Learning Systems (<strong>TNNLS</strong>).2022, 35(4): 5092-5102. <span style="color: orange;">（SCI, IF=14.3, CCF Rank-B）

</div>
</div>

<!-- paper TMM-->
<div class='paper-box'><div class='paper-box-image'><div><div class="badge">TMM 2025</div><img src='images/paper/TMM-CNIE.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[CNIE: Content-Aware Non-Transferable Information Extraction for Fine-Grained Visual Categorization](https://ieeexplore.ieee.org/document/11489513)


Q.Q Li, **Shuo Ye** #, Y.F. Diao, D. Guo, Y.T. Wei, S.T. Xia and Z.T. Yu #. IEEE Transactions on Multimedia (<strong>TMM</strong>). <span style="color: gray;">（SCI, IF=9.7， CCF Rank-A）

</div>
</div>


 
[15][SeRoNet: Semantic-Aware Channel Routing for UAV Visible-Infrared Object Detection](https://ieeexplore.ieee.org/document/11693056). Tang Ying\*, **Shuo Ye\***, Zitong Yu #. IEEE Transactions on Geoscience and Remote Sensing (<strong>TGRS</strong>), 2026 <span style="color: gray;">（SCI, IF=9.398, CCF Rank-B）

[14][面向少样本训练的轻量级军事伪装目标分割方法与数据集]. **叶硕**, 郝超, 余梓彤 #，尧思远，操晓春. 中国图象图形学报, 2026

[13][YUV20K: A Complexity-Driven Benchmark and Trajectory-Aware Alignment Model for Video Camouflaged Object Detection](https://rdcu.be/ECS1qWDSR1aa). Yiyu Liu\*, **Shuo Ye\***, Chao Hao, Zitong Yu #. Visual Intelligence (<strong>VI</strong>), 2026 <a href="https://github.com/K1NSA/YUV20K" style="color: green;">[Dataset]</a>

[12][PCA: Persistence-Aware Compression and Aggregation for Fast Video Large Language Models](https://arxiv.org/abs/2607.22726). Zihan Song\*, **Shuo Ye\***, Bo Zhao, Ruixin Zhang, Jiayu Zhang, Shouhong Ding, Zitong Yu #. ACM International Conference on Multimedia (<strong>ACM MM</strong>), 2026 <span style="color: gray;">（CCF Rank-A）

[11][Asymmetric Cross-Modal Fine-Grained Visual Categorization: ACF-Net and the BirdPro Benchmark]. 
Bohan Deng, **Shuo Ye #**, and Zitong Yu. Pattern Recognition and Computer Vision (<strong>PRCV</strong>), 2026 <span style="color: gray;">（CCF Rank-C）

[10][High-Resolution Underwater Camouflaged Object Detection: GBU-UCOD Dataset and Topology-Aware and Frequency-Decoupled Networks](https://authors.elsevier.com/c/1nQmmcAmz32BQ).
Wenji Wu *, **Shuo Ye\***, Yiyu Liu, Jiguang He, Zhuo Wang #, and Zitong Yu #. Pattern Recognition Letters (<strong>PRL</strong>), 2026 <span style="color: gray;">（SCI, IF=3.3）<a href="https://github.com/Wuwenji18/GBU-UCOD" style="color: green;">[Dataset]</a>

[9][Av-Master: Dual-Path Comprehensive Perception Makes Better Audio-Visual Question Answering](https://ieeexplore.ieee.org/document/11598911). Jiayu Zhang *, **S Ye** *, Qilang Ye, Xun Lin, Zihan Song, Zitong Yu #. IEEE Transactions on Circuits and Systems for Video Technology (<strong>TCSVT</strong>), 2026 <span style="color: gray;">（SCI, IF=10.79）

[8][HRR: Hierarchical Retrospection Refinement for Generated Image Detection](https://www.sciencedirect.com/science/article/abs/pii/S0167865526001376). P.P Yuan, Z.J. Xie, **S Ye** #; Y.F Tao; X.C Wu; Y.L. Wang. Pattern Recognition Letters (<strong>PRL</strong>), 2026 <span style="color: gray;">（SCI, IF=3.3）


[7][Retrieving to Recover: Towards IncompleteAudio-Visual Question Answering via Semantic-consistent Purification](https://arxiv.org/abs/2604.10695). J.Y. Zhang *, **S Ye** *, Q.L. Ye. Z.H Song, J.J. Huang, Z.T. YU. Annual Meeting of the Association for Computational Linguistics  (<strong>ACL</strong>), 2026 <span style="color: gray;">（CCF Rank-A）


[6][IKA2: Internal Knowledge Adaptive Activation for Robust Recognition in Complex Scenarios](https://link.springer.com/article/10.1007/s11633-025-1618-5).
**S Ye\***, L.X. Chen\*, Q.Q Li, J.Y. Zhang, C.M. Chen and S.T. Xia. Machine Intelligence Research (<strong>MIR</strong>), 2025 <span style="color: gray;">（SCI, IF=8.7）

[5][FN-Net: Adaptive Data Augmentation Network for Fine-Grained Visual Categorization](https://www.sciencedirect.com/science/article/abs/pii/S003132032500278X?via%3Dihub).
**Shuo Ye**, Q.M. Peng#, Y.M. Cheung, Y. Wang, Z.Z. Q and X.G. You. Pattern Recognition (<strong>PR</strong>), 2025, 165: 111618. <span style="color: orange;">（SCI, IF=7.5, CCF Rank-B）

[4][VCE: Visual Concept Embedding for Open-set Fine-Grained Image Retrieval](https://www.sciencedirect.com/science/article/abs/pii/S0950705125013528). Y.T. Wang, **S Ye** #, W.J. Hou, S.H. Chen. Knowledge-Based Systems (<strong>KBS</strong>), 2025 <span style="color: gray;">（SCI, IF=7.6）

[3][Detail Reinforcement Diffusion Model: Augmentation Fine-Grained Visual Categorization in Few-Shot Conditions](https://ieeexplore.ieee.org/document/10564580). T.X. Wu, **S Ye** #, S.H. Chen, Q.M. Peng # and X.G. You. IEEE Transactions on Emerging Topics in Computational Intelligence (<strong>TETCI</strong>), 2025, vol. 9, no. 1, pp. 630-640. <span style="color: gray;">（SCI, IF=5.3）

[2][R2-Trans: Fine-Grained Visual Categorization with Redundancy Reduction](https://www.sciencedirect.com/science/article/abs/pii/S026288562400026X). **S Ye**, S.J. Yu #, Y. Wang and X.G. You #. Image and Vision Computing (<strong>IVC</strong>), 2024, 143: 104923. <span style="color: gray;">（SCI, IF=4.7）

[1][Coping with Change: Learning Invariant and Minimum Sufficient Representations for Fine-Grained Visual Categorization](https://www.sciencedirect.com/science/article/abs/pii/S1077314223002175). **S Ye**, S.J. Yu #, W.J. Hou, Y. Wang and X.G. You #. Computer Vision and Image Understanding (<strong>CVIU</strong>), 2023, 237: 103837. <span style="color: gray;">（SCI, IF=4.5, CCF Rank-B）

<h2 >Honors and Awards</h2>
- *2026.07*, Awarded as <a href="https://mp.weixin.qq.com/s/yFI_aSeFASqC3xKK3wtZig?from=groupmessage&scene=1&subscene=10000&sessionid=1783299703&clicktime=1783308956&enterid=1783308956&ascene=1&fasttmpl_type=0&fasttmpl_fullversion=8329678-zh_CN-zip&fasttmpl_flag=0&realreporttime=1783308956938" title=""> 2026 GDSIG Natural Science Award First Prize </a> (广东省图象图形学会自然科学一等奖).
- *2024.12*, China International College Students' Innovation Competition (Hubei). **Gold Award**. 
- *2021.10*, iFLYTEK A.I. Advertisement Image Material Classification Algorithm Challenge (9/739).
- *2021.04*, CVPR Safe AI Challenger Program: White-box Adversarial Attacks on Defense Models (33/1681).

<h2 >Organizing Scientific Activities</h2>

  -  <a href="https://sites.google.com/view/svc-cvpr26" title=""> 2nd Workshop and Challenge on Subtle Visual Computing (SVC)</a> @ CVPR 2026

<h2 >Professional Services</h2>

- *Journal Reviewer*: 
  - IEEE Transactions on Image Processing 
  - IEEE Transactions on Neural Networks and Learning Systems
  - IEEE Transactions on Circuits and Systems for Video Technology 
  - IEEE Transactions on Emerging Topics in Computational Intelligence 
  - Pattern Recognition
  - Expert Systems with Applications
  - Knowledge-Based Systems
  - Neural Networks

- *Membership*:
  - IEEE/CCF/CSIG/CIE Member
  - CSIG生物特征识别专业委员会委员
  - GDSIG情感计算专委会委员

- *Session Chair*:
  - <a href="https://mp.weixin.qq.com/s/Ds_aUiUB9V3jdx2CTlTIYA" title=""> CCBR'25</a>. 

- *Panel*:
  - <a href="https://mp.weixin.qq.com/s/X9GbIJ9q-mVJP0HcPY5gOA" title=""> CCIG'26</a>. 

- *Invited talks*:
  - <a href="https://mp.weixin.qq.com/s/AaFoeDwgfXGMCCGOPMh5LA?from=groupmessage&scene=1&subscene=10000&sessionid=1792025561&clicktime=1792035863&enterid=1792035863&ascene=1&fasttmpl_type=0&fasttmpl_fullversion=8477837-zh_CN-zip&fasttmpl_flag=0&realreporttime=1792035863042" title=""> Visual Intelligence国际博士后（博士）学术前沿研讨会'10.17.2026</a>.

<h2 >Experience</h2>

I have studied/interned/worked in the following affiliations.

<p align="left">
<img src="images/Experience-HUST.jpg" width="15%" />
<img src="images/Experience-Fiberhome.jpg" width="15%" />
<img src="images/TS.jpg" width="15%" />
<img src="images/GBU.png" width="15%" />
<img src="images/MUST.png" width="12%" />
</p>

<!-- - *2020.3 – 2020.9*, Fortsense, In-Screen Fingerprint Group. *Research Intern*.
Topic: Image Classification, Signal Verification. -->


