此处会列出涉及算法的常见问题以及相应的注意事项和解决方案。

# 常见问题

1. **Q: 每个算法组件的参数列表应该去哪里查看？**  
A: 我们在github上有参数列表[文件](https://github.com/FederatedAI/FATE/tree/master/federatedml/param).
同时在example下各个算法中，也有例子的配置文件可供大家参考。
后续会有专门的文档页面。

2. **Q: federatedml相关的文档都有哪些？**  
A: 我们在github的federatedml文件夹下有各个算法的列表，对应算法有链接连到具体算法的文档中。
具体可以参考：
https://github.com/FederatedAI/FATE/tree/master/federatedml

3. **Q: Guest,Host, Arbiter分别是什么?**  
A: Guest表示数据应用方，Host是数据提供方，在纵向算法中，Guest往往是有标签y的一方。arbiter是用来辅助多方完成联合建模的，主要的作用是用来聚合梯度或者模型,比如纵向lr里面,各方将自己一半的梯度发送给arbiter，然后arbiter再联合优化等等,arbiter还参与以及分发公私钥，进行加解密服务等等

4. **Q: 为什么只能是Guest发起任务?**  
A: 因为Guest是数据应用方，在纵向模型的建模中往往是有y的一方。通常整个建模任务通常是服务于y的业务逻辑的，因此也只有guest需要应用这一模型。同时，如果允许Host方任意发起建模流程，有可能会有Guest方的数据泄露风险。

5. **Q: 如何对建好的模型做离线预测?** 
A: 在训练好模型以后，记录下model version和model id(可以在提交任务的runtime_conf下面找到，或者根据fate flow接口按照jobid查询到)，然后在example下，有一个样例的predict配置，将两项内容填进去，同时配好多方信息，再启动任务即可。
具体流程可参考[文档](https://github.com/FederatedAI/FATE/tree/master/examples/federatedml-1.0-examples#step3-start-your-predict-task).

6. **Q: 现在哪些算法支持多个host建模了呢**  
A: 目前交集(Intersect)，横向和纵向的逻辑回归(Homo/Hetero-LR)，纵向的线性回归(Hetero-LinR)、纵向SecureBoost,联邦特征分箱和联邦特征选择均已支持多个数据提供方(Host)参与建模。

7. **Q: 多host的任务配置如何配**  
A: 各支持多host的模块均在https://github.com/FederatedAI/FATE/tree/master/examples 里提供多host配置样例。可以参考样例调整配置。

8. **Q: 如何使用Spark模式**  
A:
	1. 首先需要部署yarn环境，并把SPARK_HOME加入fate_flow启动脚本
	2. 在conf的job_parameters中加入”backend”: 1

9. **Q: 支持哪些Spark提交模式**  
A: 目前仅支持Spark-Client模式

10. **Q: FATE计算流程里怎样调用spark？**  
A: 存储跟federation依赖eggroll; fateflow用spark submit 提交任务。

11. **Q: 最多可以多少方参与？ 性能如何？是否可以一方发起所有操作？**    
A: 目前横向可以支持多方，单机版本至少10个并行跑过没问题（分布式版本，目前没用那么多机器测试）。多方的性能数据暂时还没统计。目前就是FATE就是通过一方来发起所有任务，其他方不需要任何手动操作。

12. **Q: 如何对参与联邦的各方中的数据质量进行评价，以避免脏数据对联邦模型的影响?**    
A: 可以通过对加入方的数据对模型提升效果来评判。目前参与横向联邦的数据需要在各方中全部对齐，后续如何解决仅在本方中独有的数据参与联邦学习。这个问题可以通过联邦迁移学习来解决

13. **Q: role parameter 与 algorithm parameter的区别？**  
A: role_parameters表示的是各个party独有的参数，比如输入数据的表库名、以及对该数据的处理方法。 algorithm_parameters表示的是算法各方共同的运行参数，大部分情况下算法参数都可以写在algorithm_parameters.

14. **Q: 替换新数据后，为什么训练模型会报overflow/infinite错误？**  
A: 在计算梯度的时候，LR使用了0点附近的泰勒展开的，如果偏离0点太多，有可能误差会很大，导致浮点数爆炸了。可以通过数据归一化避免。

15. **Q: MIN_BATCH_SIZE 为什么默认为 10？能设置更小的值吗?**  
A: 出于安全的考虑，如果太低，比如每一条数据更新一次，arbiter就有机会通过两轮梯度的差值解出原始数据。

16. **Q: Guest/Host可以有一方没有feature吗？**  
A: 目前纵向场景不支持某一方没有feature。如果guest只有id和y，可以考虑添加一列特征，值都是0.00001这样。不过这种做法存在一定风险。
目前FATE的组件需要特征不为空：因为在纵向联邦场景，我们认为双方都需要有数据参与建模，如果某一方特征为空，我们更希望这被提前感知到。

17. **Q: 如果有一方的模型效果比较差或者有一方恶意的降低模型效果，最后会不会拉低多方的平均的模型效果？**  
A: 可以参考数据并行的分布式训练来考虑：
    1. 一方模型效果比较差: 如果是这一方数据很差(脏数据), 那看这一方的权重，会一定程度拉低效果；如果仅仅是这一方的数据比较偏，那其实影响有可能是正面的
    2. 一方恶意降低模型效果: 用模型平均防范不了恶意攻击导致的建模效果降低，也有一些方法可以减少损害 比如改用调和平均。不过我们这边的假设是honest but curious，这种不遵守协议的并不符合。

18. **Q: FATE现在使用了哪些加密协议呢？**  
A: 我们会根据不同算法特点选择合适的加密算法。
目前我们除用到同态加密Paillier外，还实现了secret-share （SPDZ），将其用在纵向pearson相关性计算算法，DNN没有使用。

19. **Q: 可以不加密使用FATE交互吗？**  
A: FATE本身定位为一种安全的计算框架，我们会根据不同场景，不同算法设计不同加密机制，同一个算法也会支持不同等级的加密机制供用户选择。但是完全不加密的方式，目前FATE还不提供

20. **Q: 各种examples使用样例数据的来源?**  
A: 请参照相关说明[文档](https://github.com/FederatedAI/FATE/tree/master/examples/data).

21. **Q: 如何在job配置文件中设置某参数数值为空（None）？**  
A: 配置文件中设为null即可。

22. **Q: 在处理数据时报错 AttributeError:"NoneType object has no items"？**  
A: 前期版本中eggroll不支持单个超过32M数值，此问题已在1.3版本修正，更新版本后可解决此问题。

