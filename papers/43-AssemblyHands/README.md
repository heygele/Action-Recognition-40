[细粒度动作识别](../../03-细粒度动作识别/README.md)　/　[上一篇 Ego-Exo4D](../42-Ego-Exo4D/README.md)　/　[下一篇 HTT](../44-HTT/README.md)

# 43　AssemblyHands（CVPR 2023）

**手指位置估得更准，拧上和拧下就都更好认吗？**

## 1. 论文与分类

**AssemblyHands: Towards Egocentric Activity Understanding via 3D Hand Pose Estimation**

Takehiko Ohkawa、Kun He、Fadime Sener、Tomas Hodan、Luan Tran、Cem Keskin

[正式发表记录](https://openaccess.thecvf.com/content/CVPR2023/html/Ohkawa_AssemblyHands_Towards_Egocentric_Activity_Understanding_via_3D_Hand_Pose_Estimation_CVPR_2023_paper.html) / [论文 PDF](https://arxiv.org/pdf/2304.12301) / [表 5，PDF 第 8 页](https://arxiv.org/pdf/2304.12301#page=8) / [数据工具](https://github.com/facebookresearch/assemblyhands-toolkit)

| 研究任务 | 输入模态 | 学习范式 | 技术路线 | 应用场景 |
| --- | --- | --- | --- | --- |
| 细粒度动作识别、装配动词分类 | RGB、手部骨架 | 监督学习 | 手部姿态估计、图卷积 | 双手装配 |

**实现与资料**　作者提供数据加载与 visualization/visualizer.py。可以先看手指轨迹，仓库不等于完整的表 5 训练代码。

## 2. 作者想解决什么问题？

看到螺丝，只知道人在装配。要分清把螺丝放到孔位、拧紧和拧松，需要知道手相对零件怎么动。论文第 5 张表专门用动作分类检验手部姿态。

## 3. 输入和输出长什么样？

**输入**　第一视角视频先转成连续的三维手部关键点，分类器读取关键点序列。

**输出**　六个动词之一，分别是拿起、放下、定位、移除、拧上、拧下。

## 4. 数据怎样划分，读哪组实验？

按作者自动标注数据的训练和评估划分，固定 MS-G3D 分类方法，比较不同来源的手部姿态。只评估论文选出的六类。

## 5. 方法是怎样一步步做出来的？

1. 用多视角信息生成三维手部标注，补充人工标注。
2. 训练 SVEgoNet 从第一视角估计三维关节。
3. 把手的时序轨迹交给 MS-G3D，让它同时观察手指之间的结构和跨帧变化。

## 6. 数据经过哪些步骤？

```mermaid
flowchart LR
  A["第一视角"] --> B["三维手关节序列"] --> C["MS-G3D"] --> D["六类动词"]
```

## 7. 和前面的思路有什么区别？

对照仓库[第 14 篇 MS-G3D](../14-MS-G3D/README.md)。这里沿用图卷积分类方法，把比较重点放在输入姿态的质量。

## 8. 评价指标怎么看？

MPJPE 是关节位置的平均欧氏误差，越小越好。Avg. Verb Acc. 是六个动词准确率的平均值，越大越好。

## 9. 实验能说明什么？

**[表 5，PDF 第 8 页](https://arxiv.org/pdf/2304.12301#page=8)**　UmeTrack 与 SVEgoNet 的 MPJPE 分别为 32.91 和 21.92，平均动词准确率分别为 50.3% 和 54.7%。remove 从 29.2% 降至 27.4%，unscrew 从 59.6% 升至 63.7%。

得到更准的关节有助于整体分类，但不同动词获益不一。表中 91.1% 是相对自动标注参考结果的比例，不能当作动词准确率。

## 10. 结论能推到哪一步？

只看手的轨迹很难确定零件是否已经脱离。自动标注本身也可能有误差。

## 11. 读完试着回答

**我问**　如何检查 remove 为什么容易认错？

**参考回答**　先从图 6 的混淆矩阵找出最常见的错误去向，再在这些样本中检查物体是否被遮住。

[细粒度动作识别](../../03-细粒度动作识别/README.md)　/　[上一篇 Ego-Exo4D](../42-Ego-Exo4D/README.md)　/　[下一篇 HTT](../44-HTT/README.md)
