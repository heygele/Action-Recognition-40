[细粒度动作识别](../../03-细粒度动作识别/README.md)　/　[上一篇 MA-Bench](../41-MA-Bench/README.md)　/　[下一篇 AssemblyHands](../43-AssemblyHands/README.md)

# 42　Ego-Exo4D（CVPR 2024）

**训练时多架一台相机，第一视角识别就一定更准吗？**

## 1. 论文与分类

**Ego-Exo4D: Understanding Skilled Human Activity from First- and Third-Person Perspectives**

Kristen Grauman、Andrew Westbury、Lorenzo Torresani 等，完整名单见 [论文清单](../../papers.csv)。

[正式发表记录](https://openaccess.thecvf.com/content/CVPR2024/html/Grauman_Ego-Exo4D_Understanding_Skilled_Human_Activity_from_First-_and_Third-Person_Perspectives_CVPR_2024_paper.html) / [论文 PDF](https://arxiv.org/pdf/2311.18259) / [表 6，PDF 第 31 页](https://arxiv.org/pdf/2311.18259#page=31) / [基准代码](https://github.com/EGO4D/ego-exo4d-keystep/tree/main/fine_grained)

| 研究任务 | 输入模态 | 学习范式 | 技术路线 | 应用场景 |
| --- | --- | --- | --- | --- |
| 细粒度动作识别、关键步骤识别 | RGB、多视角 | 监督学习、对比学习 | 多视角对齐、视频编码器 | 技能操作 |

**实现与资料**　作者基准的 fine_grained 目录下的 train.py 与 eval_json.py 对应训练和评估。先检查配置启用了哪些视角。

## 2. 作者想解决什么问题？

同一位操作者安装零件。头戴相机能看清手指，外部相机能看见身体怎样发力。两个角度互补，但画面差异也会让模型学到相机位置。

## 3. 输入和输出长什么样？

**输入**　训练时可看同步的第一、第三视角片段。细粒度关键步骤测试只给第一视角 RGB 视频。

**输出**　给定片段对应的步骤名称。步骤边界已给定，整项技能的名称无法替代这个答案。

## 4. 数据怎样划分，读哪组实验？

读附录的 fine-grained keystep recognition。表 6 中 Train data 是训练视角，右边两列均为第一视角，比较时固定 Test 列。

## 5. 方法是怎样一步步做出来的？

1. 用同步时间把两台相机录到的同一步骤配成一对。
2. VI Encoder 将同步片段作为正对、非同步片段作为负对，先学共同信息。
3. 再用步骤标签训练分类器，测试只输入头戴视频。

## 6. 数据经过哪些步骤？

```mermaid
flowchart LR
  A["同步双视角"] --> B["片段对比学习"] --> C["步骤分类器"] --> D["第一视角预测"]
```

## 7. 和前面的思路有什么区别？

可以把多视角视频都当成训练样本，也可以主动告诉模型哪些片段记录了同一时刻。两种训练方式用到的监督不同。

## 8. 评价指标怎么看？

Top-1 是得分最高的步骤恰好答对的片段比例。这里读扩展版 PDF 的测试集列。

## 9. 实验能说明什么？

**[表 6，PDF 第 31 页](https://arxiv.org/pdf/2311.18259#page=31)**　TimeSFormer（K600）由仅用第一视角的 35.93% 变为双视角的 31.04%。EgoVLPv2（EgoExo4D 预训练）同样改变训练视角，37.72% 变为 38.76%。VI Encoder 为 41.53%。

前两对结果方向相反。VI Encoder 提供了一种利用同步关系的办法，但与前两组相比也换了训练方案。

## 10. 结论能推到哪一步？

同步拍摄需要额外设备。表中的分类分数没有衡量模型能否独自从长视频里找到步骤边界。

## 11. 读完试着回答

**我问**　如果把外部视频错开十秒，谁最容易受影响？

**参考回答**　把时间同步当作正对依据的训练会收到错误监督。可保留其他条件，逐步加大错位量做验证。

[细粒度动作识别](../../03-细粒度动作识别/README.md)　/　[上一篇 MA-Bench](../41-MA-Bench/README.md)　/　[下一篇 AssemblyHands](../43-AssemblyHands/README.md)
