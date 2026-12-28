[细粒度动作识别](../../03-细粒度动作识别/README.md)　/　[上一篇 H2OTR](../45-H2OTR/README.md)　/　[下一篇 DiA](../47-DiA/README.md)

# 46　PeVL（CVPR 2024）

**为什么给跳水视频配上骨架和文字，还需要设计它们怎样交换信息？**

## 1. 论文与分类

**PeVL: Pose-Enhanced Vision-Language Model for Fine-Grained Human Action Recognition**

Haosong Zhang、Mei Chee Leong、Liyuan Li、Weisi Lin

[正式发表记录](https://openaccess.thecvf.com/content/CVPR2024/html/Zhang_PeVL_Pose-Enhanced_Vision-Language_Model_for_Fine-Grained_Human_Action_Recognition_CVPR_2024_paper.html) / [论文 PDF](https://openaccess.thecvf.com/content/CVPR2024/papers/Zhang_PeVL_Pose-Enhanced_Vision-Language_Model_for_Fine-Grained_Human_Action_Recognition_CVPR_2024_paper.pdf) / [表 4，PDF 第 7 页](https://openaccess.thecvf.com/content/CVPR2024/papers/Zhang_PeVL_Pose-Enhanced_Vision-Language_Model_for_Fine-Grained_Human_Action_Recognition_CVPR_2024_paper.pdf#page=7) / 未确认作者代码

| 研究任务 | 输入模态 | 学习范式 | 技术路线 | 应用场景 |
| --- | --- | --- | --- | --- |
| 细粒度动作识别 | RGB、人体姿态、文本 | 迁移学习、对比学习 | 视觉语言模型、跨模态交互 | 跳水、体操 |

**实现与资料**　未确认与该论文对应的作者实现。复核时从第 3 节的两个交互方向开始，表 5 可检查去掉任一方向后的表现。

## 2. 作者想解决什么问题？

运动员在画面中越来越小，身体是抱膝还是屈体很容易看错。骨架能突出关节位置，彩色图像仍保留骨架估计可能漏掉的外观信息。

## 3. 输入和输出长什么样？

**输入**　表 4 使用 16 帧 RGB、48 帧人体姿态和类别文本，视觉骨干为 ViT-B/16。

**输出**　视频对应的动作标签，本文重点看 Diving48 的 48 类分类。

## 4. 数据怎样划分，读哪组实验？

采用论文的 Diving48 标准划分，按同一张消融表逐行比较。两路采样帧数不同，不能当作同一序列连续的 64 帧。

## 5. 方法是怎样一步步做出来的？

1. 分别编码视频、姿态和类别文字，训练小型适配层。
2. 用 UCMR 让姿态向视频提供运动线索，也让视频反过来修正姿态特征。
3. 用 SGMC 在多个层次对齐模态，并按文本的语义关系调节对比学习。

## 6. 数据经过哪些步骤？

```mermaid
flowchart LR
  A["视频与姿态编码"] --> B["双向特征修正"] --> C["与类别文本对齐"] --> D["动作类别"]
```

## 7. 和前面的思路有什么区别？

直接拼接姿态和视频只给了模型更多输入。表 4 继续控制输入，检查双向信息交换与对比学习分别带来多少变化。

## 8. 评价指标怎么看？

Top-1 看第一名。Top-5 只要求正确类别进入前五，本页统一使用 Top-1。

## 9. 实验能说明什么？

**[表 4，PDF 第 7 页](https://openaccess.thecvf.com/content/CVPR2024/papers/Zhang_PeVL_Pose-Enhanced_Vision-Language_Model_for_Fine-Grained_Human_Action_Recognition_CVPR_2024_paper.pdf#page=7)**　带适配层的三模态方案为 87.3%，加 UCMR 为 90.6%，再加 SGMC 为 91.9%。

在这个添加顺序下，后两步分别增加 3.3 和 1.3 个百分点。不能把全部 4.6 个百分点都归给一个模块。

## 10. 结论能推到哪一步？

部署成本还要考虑姿态提取。若估计器把手腕和膝盖弄错，视频分支能弥补多少，需另做噪声实验。

## 11. 读完试着回答

**我问**　为什么最后一步只和上一行比较？

**参考回答**　这样比较时两行已有相同的适配层和跨模态修正模块，增加的是 SGMC。

[细粒度动作识别](../../03-细粒度动作识别/README.md)　/　[上一篇 H2OTR](../45-H2OTR/README.md)　/　[下一篇 DiA](../47-DiA/README.md)
