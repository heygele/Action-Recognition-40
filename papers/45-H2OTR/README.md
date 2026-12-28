[细粒度动作识别](../../03-细粒度动作识别/README.md)　/　[上一篇 HTT](../44-HTT/README.md)　/　[下一篇 PeVL](../46-PeVL/README.md)

# 45　H2OTR（CVPR 2023）

**两只手都在瓶口附近，哪只手真的碰到了瓶盖？**

## 1. 论文与分类

**Transformer-Based Unified Recognition of Two Hands Manipulating Objects**

Hoseong Cho、Chanwoo Kim、Jihyeon Kim、Seongyeong Lee、Elkhan Ismayilzada、Seungryul Baek

[正式发表记录](https://openaccess.thecvf.com/content/CVPR2023/html/Cho_Transformer-Based_Unified_Recognition_of_Two_Hands_Manipulating_Objects_CVPR_2023_paper.html) / [论文 PDF](https://openaccess.thecvf.com/content/CVPR2023/papers/Cho_Transformer-Based_Unified_Recognition_of_Two_Hands_Manipulating_Objects_CVPR_2023_paper.pdf) / [表 4，PDF 第 7 页](https://openaccess.thecvf.com/content/CVPR2023/papers/Cho_Transformer-Based_Unified_Recognition_of_Two_Hands_Manipulating_Objects_CVPR_2023_paper.pdf#page=7) / [作者演示](https://github.com/chohoseong/H2OTR)

| 研究任务 | 输入模态 | 学习范式 | 技术路线 | 应用场景 |
| --- | --- | --- | --- | --- |
| 细粒度动作识别、手部交互识别 | RGB、三维几何 | 监督学习 | Transformer、接触建模 | 双手操作 |

**实现与资料**　作者仓库可看 demo.py、models 和预训练权重说明。这里没有验证从头训练流程。

## 2. 作者想解决什么问题？

画面上两个区域重叠，现实里可能还隔着几厘米。要区分握住、松手和转动，除了手在哪里，还可以观察手和物体的哪些部分靠得最近。

## 3. 输入和输出长什么样？

**输入**　第一视角 RGB 视频。手和物体的网格、位姿与接触信息由模型估计。

**输出**　手和物体的几何信息，以及整段交互的动作类别。

## 4. 数据怎样划分，读哪组实验？

论文在 H2O 和 FPHA 上评测。表 4 有 H2O 验证集和测试集两列，这里只比较测试集，并固定采样点数。

## 5. 方法是怎样一步步做出来的？

1. 逐帧估计双手与物体姿态和物体类别。
2. 根据三维表面关系构建接触图，描述哪些点靠近彼此。
3. 把网格、接触与物体信息沿时间汇总，预测交互动作。

## 6. 数据经过哪些步骤？

```mermaid
flowchart LR
  A["RGB 视频"] --> B["双手与物体网格"] --> C["接触图"] --> D["时序交互识别"]
```

## 7. 和前面的思路有什么区别？

HTT 提醒我们保留较长的动作过程，H2OTR 进一步把接触位置表示为可供分类器读取的特征。两个思路可以分别分析。

## 8. 评价指标怎么看？

以 H2O Test Acc. 为准。采样点数是三维网格上的点数，与视频帧数无关。

## 9. 实验能说明什么？

**[表 4，PDF 第 7 页](https://openaccess.thecvf.com/content/CVPR2023/papers/Cho_Transformer-Based_Unified_Recognition_of_Two_Hands_Manipulating_Objects_CVPR_2023_paper.pdf#page=7)**　同为 2,000 个采样点，Mesh w/o Contact 为 86.8%，Mesh w/ Contact 为 90.9%。Pose 单独输入为 89.3%。

固定网格采样后，加入接触信息提高 4.1 个百分点。只换成点数更多的网格，表现还低于姿态输入。

## 10. 结论能推到哪一步？

接触来自估计几何，无法直接测出握力。姿态或物体网格偏移也会造成虚假的接触。

## 11. 读完试着回答

**我问**　若改成 500 个采样点再比较会怎样？

**参考回答**　点数和接触机制会同时变化。要解释其中一项，先把另一项固定。

[细粒度动作识别](../../03-细粒度动作识别/README.md)　/　[上一篇 HTT](../44-HTT/README.md)　/　[下一篇 PeVL](../46-PeVL/README.md)
