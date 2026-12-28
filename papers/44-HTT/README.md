[细粒度动作识别](../../03-细粒度动作识别/README.md)　/　[上一篇 AssemblyHands](../43-AssemblyHands/README.md)　/　[下一篇 H2OTR](../45-H2OTR/README.md)

# 44　HTT（CVPR 2023）

**手指姿态和完整动作，应该看同样长的视频吗？**

## 1. 论文与分类

**Hierarchical Temporal Transformer for 3D Hand Pose Estimation and Action Recognition from Egocentric RGB Videos**

Yilin Wen、Hao Pan、Lei Yang、Jia Pan、Taku Komura、Wenping Wang

[正式发表记录](https://openaccess.thecvf.com/content/CVPR2023/html/Wen_Hierarchical_Temporal_Transformer_for_3D_Hand_Pose_Estimation_and_Action_CVPR_2023_paper.html) / [论文 PDF](https://arxiv.org/pdf/2209.09484) / [表 5，PDF 第 8 页](https://arxiv.org/pdf/2209.09484#page=8) / [作者代码](https://github.com/fylwen/HTT)

| 研究任务 | 输入模态 | 学习范式 | 技术路线 | 应用场景 |
| --- | --- | --- | --- | --- |
| 细粒度动作识别、手部交互识别 | RGB | 多任务学习 | 时序 Transformer、手部姿态估计 | 第一视角操作 |

**实现与资料**　先看 models 下的模块，再沿 train.py 和 eval.py 区分训练时的监督与推理输入。

## 2. 作者想解决什么问题？

拧瓶盖时，有一瞬间指尖被挡住，看旁边几帧可能补得回来。判断是打开还是盖回去，却要知道之前和之后发生了什么。

## 3. 输入和输出长什么样？

**输入**　一段第一视角 RGB 视频，网络从画面估计手部姿态和物体类别，同时保留图像特征。

**输出**　各帧的三维手部姿态，以及整段视频的交互类别。

## 4. 数据怎样划分，读哪组实验？

用 FPHA 与 H2O 各自的划分。表 5 固定姿态模块的短窗口 t 为 16，观察动作模块跨度 T 的影响。

## 5. 方法是怎样一步步做出来的？

1. 先在局部时间窗内让相邻帧交流，估计三维手部关节。
2. 把手部姿态、物体类别和图像特征送进更长的动作模块。
3. 让跨帧注意力从整段过程提取动作类别线索。

## 6. 数据经过哪些步骤？

```mermaid
flowchart LR
  A["RGB 帧"] --> B["局部姿态模块"] --> C["手与物体特征序列"] --> D["长时动作模块"] --> E["交互类别"]
```

## 7. 和前面的思路有什么区别？

将局部几何估计与长时动作识别串起来。用不同的时间跨度，可以分别处理短时遮挡和完整动作的先后关系。

## 8. 评价指标怎么看？

按测试片段计算分类准确率。表 4 讨论关节估计误差，单位和问题都不同。

## 9. 实验能说明什么？

**[表 5，PDF 第 8 页](https://arxiv.org/pdf/2209.09484#page=8)**　H2O 上保留三类特征与级联结构，T 依次为 16、32、64、128，准确率依次为 74.38%、79.34%、78.51%、86.36%。

在这几个配置里 128 帧最好。把 32 帧改成 64 帧时反而下降了 0.83 个百分点，不能概括成每增加一帧都会更好。

## 10. 结论能推到哪一步？

动作模块可利用后续画面。若任务只允许观察开头，要重新规定采样和评测方式。

## 11. 读完试着回答

**我问**　怎样单独检查物体标签的贡献？

**参考回答**　在相同 t、T 下对照表 5 最后一行与去掉 Object Label 的一行。两列结果对应不同数据集，先选定一列。

[细粒度动作识别](../../03-细粒度动作识别/README.md)　/　[上一篇 AssemblyHands](../43-AssemblyHands/README.md)　/　[下一篇 H2OTR](../45-H2OTR/README.md)
