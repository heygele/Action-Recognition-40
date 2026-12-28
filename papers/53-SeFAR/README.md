[细粒度动作识别](../../03-细粒度动作识别/README.md)　/　[上一篇 FinePseudo](../52-FinePseudo/README.md)　/　[下一篇 OAP-AOP](../54-OAP-AOP/README.md)

# 53　SeFAR（AAAI 2025）

**把动作视频倒放当作数据增强，标签会不会也跟着变？**

## 1. 论文与分类

**SeFAR: Semi-supervised Fine-grained Action Recognition with Temporal Perturbation and Learning Stabilization**

Yongle Huang、Haodong Chen、Zhenbang Xu、Zihan Jia、Haozhou Sun、Dian Shao

[正式发表记录](https://ojs.aaai.org/index.php/AAAI/article/view/32400) / [论文 PDF](https://arxiv.org/pdf/2501.01245) / [表 4，PDF 第 7 页](https://arxiv.org/pdf/2501.01245#page=7) / [作者代码](https://github.com/KyleHuang9/SeFAR)

| 研究任务 | 输入模态 | 学习范式 | 技术路线 | 应用场景 |
| --- | --- | --- | --- | --- |
| 细粒度动作识别 | RGB | 半监督学习 | 双层时间采样、教师学生模型 | 体操、跳水 |

**实现与资料**　从 train.sh 和 configs/TimeSformer_base_ssl.yaml 查训练入口。读图 2 时分清短片段与上下文片段。

## 2. 作者想解决什么问题？

慢一点播放开盖，通常还是开盖。整段倒放却可能像盖回去。半监督训练要求不同版本尽量保持同一个标签，因此必须考虑动作方向。

## 3. 输入和输出长什么样？

**输入**　一段视频的弱增强和强增强版本。教师给弱增强版本产生监督信号，学生学习较强扰动下的分类。

**输出**　动作类别预测，以及无标签样本在训练中应占的权重。

## 4. 数据怎样划分，读哪组实验？

表 1(a) 的 Gym99、Gym288 是体操动作类别集合。Diving 列指 FineDiving。用表 4 对照时间扰动，再到表 1(a) 查看 5% 标注设置。

## 5. 方法是怎样一步步做出来的？

1. 抽取短的局部时间片段，再抽取覆盖较长过程的上下文片段。
2. 强增强时翻转短片段内部顺序，保留上下文的整体方向。
3. 结合教师预测的平均置信度与波动程度，减轻不稳定预测的影响。

## 6. 数据经过哪些步骤？

```mermaid
flowchart LR
  A["局部扰动与上下文"] --> B["学生预测"] --> C["用教师信号和稳定性加权"] --> D["分类"]
```

## 7. 和前面的思路有什么区别？

FinePseudo 关心两个样本的阶段能否匹配。SeFAR 关心同一视频在增强后是否还保留可辨的动作过程。

## 8. 评价指标怎么看？

比较时间增强时看同一数据集、同一列的 Top-1。表 1(a) 还分别报告 ViT-S 和 ViT-B。

## 9. 实验能说明什么？

**[表 4，PDF 第 7 页](https://arxiv.org/pdf/2501.01245#page=7)**　Gym99 上仅空间增强为 34.2%，完全倒放为 36.3%，局部扰动 Mod-Perturb 为 36.7%。表 1(a) 中 5% 标注的 SeFAR-S 和 SeFAR-B 分别为 36.7% 和 39.0%。

局部扰动比完全倒放高 0.4 个百分点。是否保留方向还需结合方向敏感的具体类别检查，不能凭总分断言每类都受益。

## 10. 结论能推到哪一步？

如果标签恰好由极短的局部先后决定，局部翻转也可能改变语义。高置信预测也可能稳定地出错。

## 11. 读完试着回答

**我问**　用 [1,2]、[5,6] 和上下文 [1,3,5,7] 示范一次增强。

**参考回答**　两个局部片段变为 [2,1] 和 [6,5]，上下文仍是 [1,3,5,7]。这是说明顺序的简化编号。

[细粒度动作识别](../../03-细粒度动作识别/README.md)　/　[上一篇 FinePseudo](../52-FinePseudo/README.md)　/　[下一篇 OAP-AOP](../54-OAP-AOP/README.md)
