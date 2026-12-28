[细粒度动作识别](../../03-细粒度动作识别/README.md)　/　[上一篇 FreqMixFormer](../49-FreqMixFormer/README.md)　/　[下一篇 STAR](../51-STAR/README.md)

# 50　HiOD（ICCV 2025）

**阅读和写字都需要低头，模型会不会只学会低头？**

## 1. 论文与分类

**Hierarchical-aware Orthogonal Disentanglement Framework for Fine-grained Skeleton-based Action Recognition**

Haochen Chang、Pengfei Ren、Haoyang Zhang、Liang Xie、Hongbo Chen、Erwei Yin

[正式发表记录](https://openaccess.thecvf.com/content/ICCV2025/html/Chang_Hierarchical-aware_Orthogonal_Disentanglement_Framework_for_Fine-grained_Skeleton-based_Action_Recognition_ICCV_2025_paper.html) / [论文 PDF](https://openaccess.thecvf.com/content/ICCV2025/papers/Chang_Hierarchical-aware_Orthogonal_Disentanglement_Framework_for_Fine-grained_Skeleton-based_Action_Recognition_ICCV_2025_paper.pdf) / [表 2，PDF 第 7 页](https://openaccess.thecvf.com/content/ICCV2025/papers/Chang_Hierarchical-aware_Orthogonal_Disentanglement_Framework_for_Fine-grained_Skeleton-based_Action_Recognition_ICCV_2025_paper.pdf#page=7) / 未确认作者代码

| 研究任务 | 输入模态 | 学习范式 | 技术路线 | 应用场景 |
| --- | --- | --- | --- | --- |
| 细粒度动作识别、易混动作分类 | 骨架 | 监督学习、对比学习 | 正交分解、层次原型 | 体操、花滑、日常动作 |

**实现与资料**　作者主页列出了论文，未确认公开训练实现。表 3 检查分解方式，表 4 检查原型和损失的组合。

## 2. 作者想解决什么问题？

头部朝向可以帮助判断大类，但对相似小类的贡献有限。若最明显的共同特征占了太大比重，手腕的细小变化就可能被掩盖。

## 3. 输入和输出长什么样？

**输入**　人体骨架随时间变化的序列，模型同时分析空间结构与动作过程。

**输出**　细粒度动作类别。训练还要利用相近类别之间的层次关系。

## 4. 数据怎样划分，读哪组实验？

主实验含 FineGYM、FSD-10 和 NTU 系列。表 2 根据 CTR-GCN 在 NTU60 上的结果分组，低于 70% 为困难类，高于 90% 为容易类。

## 5. 方法是怎样一步步做出来的？

1. 分别在空间和时间上学习表示不同粒度的基向量。
2. 用正交约束减少粗细线索的重叠，并用共享基让两类特征交换信息。
3. 利用父类关系组织粗粒度原型，同时保留子类之间的区别。

## 6. 数据经过哪些步骤？

```mermaid
flowchart LR
  A["骨架特征"] --> B["空间与时间分解"] --> C["粗细两级表示"] --> D["层次对比学习"] --> E["分类"]
```

## 7. 和前面的思路有什么区别？

把 [1,0] 与 [0,1] 想成两条互相垂直的坐标轴。沿一条轴变化不会改变另一条轴的投影。实际模型学习高维方向，方向的含义由数据和损失共同决定。

## 8. 评价指标怎么看？

同一难度组内比较不同方法，另外单看阅读等容易混淆的类别。表 1 中的四路与六路集成另计。

## 9. 实验能说明什么？

**[表 2，PDF 第 7 页](https://openaccess.thecvf.com/content/ICCV2025/papers/Chang_Hierarchical-aware_Orthogonal_Disentanglement_Framework_for_Fine-grained_Skeleton-based_Action_Recognition_ICCV_2025_paper.pdf#page=7)**　HD-GCN 到 HiOD，困难组从 66.3% 到 70.2%，容易组从 95.2% 到 95.5%。阅读一类从 63.7% 到 68.5%。

两组变化分别为 3.9 和 0.3 个百分点。阅读一类提高 4.8 个百分点，但该列没有交代错误具体流向哪些类别。

## 10. 结论能推到哪一步？

不同方法的主干和集成方式可能不同。不能把表 2 的全部差值算给正交约束。

## 11. 读完试着回答

**我问**　正交能保证一条轴只表示手、另一条只表示头吗？

**参考回答**　不能。正交只约束几何关系，具体学到了什么还要结合遮挡分析和分类错误来检验。

[细粒度动作识别](../../03-细粒度动作识别/README.md)　/　[上一篇 FreqMixFormer](../49-FreqMixFormer/README.md)　/　[下一篇 STAR](../51-STAR/README.md)
