此此处会列出算法中SecureBoost的常见问题以及相应的注意事项和解决方案。

# 常见问题

1. **Q: param中min_sample_split与min_leaf_node的区别?**
A: min_leaf_node是现在这个点能不能分裂；min_sample_split是限制分裂后的两边样本数至少达到多少

2. **Q: secureboost现在是否支持缺失值?**
A: 1.2开始secureboost支持缺失值，目前样例数据中也有带缺失值的[数据](https://github.com/FederatedAI/FATE/blob/master/examples/data/ionosphere_scale_a.csv) 可以试验。

3. **Q: validation_freqs这个参数会影响训练过程的secureboost中树的分裂嘛？还是只是用来展示当前模型在验证集上的效果？**
A: 是用来展示的。

4. **Q: secureboost现在是否支持缺失值?**
A: 1.2开始secureboost支持缺失值，目前样例数据中也有带缺失值的[数据](https://github.com/FederatedAI/FATE/blob/master/examples/data/ionosphere_scale_a.csv) 可以试验。

5. **Q: validation_freqs这个参数会影响训练过程的secureboost中树的分裂嘛？还是只是用来展示当前模型在验证集上的效果？**
A: 是用来展示的。