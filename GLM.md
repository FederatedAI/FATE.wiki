此处会列出算法中关于GLM的常见问题以及相应的注意事项和解决方案。

# 常见问题

1. **Q: homo_lr或者hetero_lr的原理？**    
A: 请参考github上的算法[介绍](https://github.com/FederatedAI/FATE/blob/master/federatedml/linear_model/logistic_regression/README.md).
我们的官网上也有详细介绍。

2. **Q: 目前1.1版本的 纵向lr好像有点慢，一次迭代通信需要3次，再加上同态加密时间开销好像很大。请问目前有比较快的策略嘛？**    
A: 相对1.0, 1.1版本已经把llr通信量降了很多，此外lr参数加密模式那里可以采用用fast模式，会快很多，内部测差不多提升一倍
