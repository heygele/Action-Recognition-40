[返回首页](../README.md) / [第 08 个研究问题](../02-研究问题/08-细粒度动作识别/README.md) / [所有论文](../papers.csv)

# 03　细粒度动作识别

同一个人，拿着同一个瓶子，旋转同一个瓶盖。画面里的人和物都没换，答案却可以是拧紧或拧松。先找出决定标签的最小变化，再问模型有没有机会看到它。

本专题新增 15 篇，按正式发表年份收录 2023 至 2026 年的 CVPR、ICCV、ECCV、NeurIPS、AAAI 和 ACM MM 主会论文。论文涉及多项任务时，只读与动作类别判别直接有关的实验。按学习顺序编号。

**第一次读，先选三篇**　[43 AssemblyHands](../papers/43-AssemblyHands/README.md) 看关节误差和分类准确率为何不同，[46 PeVL](../papers/46-PeVL/README.md) 学会读逐项消融，[50 HiOD](../papers/50-HiOD/README.md) 检查总分是否掩盖难类。

```mermaid
flowchart LR
  A["挑一对相似动作"] --> B["标出区别出现的帧和部位"]
  B --> C["确认输入能否看到区别"]
  C --> D["固定数据划分和指标"]
  D --> E["核对同表的两行"]
  E --> F["检查易错类别与例外"]
```

## 一　先确定要识别到哪一级

| 论文笔记 | 发表 | 带着问题读 | 核对原文与资料 |
| --- | --- | --- | --- |
| [41 MA-Bench](../papers/41-MA-Bench/README.md) | CVPR 2026 | 知道手碰到了上半身，就能分清摸肩和摸脖子吗？ | [表 2，PDF 第 6 页](https://arxiv.org/pdf/2603.26586#page=6) / [项目资料](https://github.com/MA-Bench/MA-Bench) |
| [42 Ego-Exo4D](../papers/42-Ego-Exo4D/README.md) | CVPR 2024 | 训练时多架一台相机，第一视角识别就一定更准吗？ | [表 6，PDF 第 31 页](https://arxiv.org/pdf/2311.18259#page=31) / [基准代码](https://github.com/EGO4D/ego-exo4d-keystep/tree/main/fine_grained) |

## 二　从手部轨迹到物体接触

| 论文笔记 | 发表 | 带着问题读 | 核对原文与资料 |
| --- | --- | --- | --- |
| [43 AssemblyHands](../papers/43-AssemblyHands/README.md) | CVPR 2023 | 手指位置估得更准，拧上和拧下就都更好认吗？ | [表 5，PDF 第 8 页](https://arxiv.org/pdf/2304.12301#page=8) / [数据工具](https://github.com/facebookresearch/assemblyhands-toolkit) |
| [44 HTT](../papers/44-HTT/README.md) | CVPR 2023 | 手指姿态和完整动作，应该看同样长的视频吗？ | [表 5，PDF 第 8 页](https://arxiv.org/pdf/2209.09484#page=8) / [作者代码](https://github.com/fylwen/HTT) |
| [45 H2OTR](../papers/45-H2OTR/README.md) | CVPR 2023 | 两只手都在瓶口附近，哪只手真的碰到了瓶盖？ | [表 4，PDF 第 7 页](https://openaccess.thecvf.com/content/CVPR2023/papers/Cho_Transformer-Based_Unified_Recognition_of_Two_Hands_Manipulating_Objects_CVPR_2023_paper.pdf#page=7) / [作者演示](https://github.com/chohoseong/H2OTR) |

## 三　看清姿态与时间方向

| 论文笔记 | 发表 | 带着问题读 | 核对原文与资料 |
| --- | --- | --- | --- |
| [46 PeVL](../papers/46-PeVL/README.md) | CVPR 2024 | 为什么给跳水视频配上骨架和文字，还需要设计它们怎样交换信息？ | [表 4，PDF 第 7 页](https://openaccess.thecvf.com/content/CVPR2024/papers/Zhang_PeVL_Pose-Enhanced_Vision-Language_Model_for_Fine-Grained_Human_Action_Recognition_CVPR_2024_paper.pdf#page=7) / 未确认作者代码 |
| [47 DiA](../papers/47-DiA/README.md) | NeurIPS 2026 | 相同的握瓶姿势，往前看和往后看分别能知道什么？ | [表 6，PDF 第 9 页](https://arxiv.org/pdf/2611.00029#page=9) / [作者代码](https://github.com/prakashchhipa/DiA-Directional-Adapter) |

## 四　专门检查容易混淆的骨架动作

| 论文笔记 | 发表 | 带着问题读 | 核对原文与资料 |
| --- | --- | --- | --- |
| [48 FR Head](../papers/48-FR-Head/README.md) | CVPR 2023 | 把写字认成阅读，这个错误还能怎样参与训练？ | [表 4，PDF 第 7 页](https://arxiv.org/pdf/2303.03729#page=7) / [作者代码](https://github.com/zhysora/FR-Head) |
| [49 FreqMixFormer](../papers/49-FreqMixFormer/README.md) | ACM MM 2024 | 同一只手都抬到脸边，能不能从运动节奏分出区别？ | [表 7，PDF 第 8 页](https://arxiv.org/pdf/2407.12322#page=8) / [作者代码](https://github.com/wenhanwu95/FreqMixFormer) |
| [50 HiOD](../papers/50-HiOD/README.md) | ICCV 2025 | 阅读和写字都需要低头，模型会不会只学会低头？ | [表 2，PDF 第 7 页](https://openaccess.thecvf.com/content/ICCV2025/papers/Chang_Hierarchical-aware_Orthogonal_Disentanglement_Framework_for_Fine-grained_Skeleton-based_Action_Recognition_ICCV_2025_paper.pdf#page=7) / 未确认作者代码 |

## 五　标注、新类别和缺帧

| 论文笔记 | 发表 | 带着问题读 | 核对原文与资料 |
| --- | --- | --- | --- |
| [51 STAR](../papers/51-STAR/README.md) | ACM MM 2024 | 没看过某个动作的视频，能靠文字里的手脚细节认出来吗？ | [表 2，PDF 第 7 页](https://arxiv.org/pdf/2404.07487#page=7) / [作者代码](https://github.com/cseeyangchen/STAR) |
| [52 FinePseudo](../papers/52-FinePseudo/README.md) | ECCV 2024 | 两位运动员做同一种动作，速度不同，该怎样给未标注视频贴标签？ | [表 1，PDF 第 11 页](https://arxiv.org/pdf/2409.01448#page=11) / [作者项目页](https://daveishan.github.io/finepsuedo-webpage/) |
| [53 SeFAR](../papers/53-SeFAR/README.md) | AAAI 2025 | 把动作视频倒放当作数据增强，标签会不会也跟着变？ | [表 4，PDF 第 7 页](https://arxiv.org/pdf/2501.01245#page=7) / [作者代码](https://github.com/KyleHuang9/SeFAR) |
| [54 OAP-AOP](../papers/54-OAP-AOP/README.md) | NeurIPS 2023 | 见过拧瓶盖，换成没见过的零件，模型还会认得拧这个动作吗？ | [表 4，PDF 第 9 页](https://arxiv.org/pdf/2308.11488#page=9) / [作者划分](https://github.com/dibschat/openvocab-egoAR) |
| [55 FineTec](../papers/55-FineTec/README.md) | AAAI 2026 | 运动员转身时恰好丢了几帧，补回来的动作可信吗？ | [表 1，PDF 第 5 页](https://arxiv.org/pdf/2512.25067#page=5) / [项目与数据](https://github.com/SmartDianLab/FineTec) |

## 哪些数字容易看错？

- **任务不同**　41 是带候选答案的视频问答，42 已给出片段，43 只分六个动词。三篇都有准确率，分母和答题条件不同。
- **难度阈值不同**　48 用 NTU120，49 和 50 用 NTU60。即便数据集相同，49 把低于 80% 的类别列入困难组，50 用 70%。
- **标注与测试条件不同**　52 和 53 的 5% 指训练标签比例。52 的 Diving48 和 53 的 FineDiving 是两个数据集。55 的重度缺帧也不能同完整输入比较。
- **统计口径不同**　假设常见类 90 段全对，稀有类 10 段全错，按样本算得 90%，按类别平均只有 50%。读 55 时把两列一起记。

## 资料与版本

实验数值取自对应链接的论文，未在本地重新训练。发表页用于核对会议和年份，表号与页码以链接中的 PDF 为准，部分是作者公开稿。代码、数据、演示和项目页分别标明。

本专题只链接原文。12 篇有 SHA-256，可用 `python download_pdfs.py --id 43` 这样的命令下载校验。45、46、50 通过会议论文页面核对，暂缺文件校验值，请用表中链接阅读。

## 目录

```text
Action-Recognition-40/
├── 03-细粒度动作识别/README.md     本页，按五组问题阅读
├── papers/41-MA-Bench/README.md   第 41 篇笔记，至第 55 篇每篇一目录
├── papers.csv                    全部论文、分类、来源和校验值
└── download_pdfs.py              按编号下载并核对已记录校验值的原文
```

原有延伸阅读见[第 08 题](../02-研究问题/08-细粒度动作识别/README.md)，包含 Frame2Freq、ProtoGCN 和 CPR-Coach，均未重复计入本专题。
