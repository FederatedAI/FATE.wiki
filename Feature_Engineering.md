此处会列出算法中关于特征工程的常见问题以及相应的注意事项和解决方案。

# 常见问题

1. **Q: Hetero Feature Selection模块中的local_only参数的具体含义是什么？**  
A：在需要使用iv的过滤器中用到，指guest端只对自己单边的特征做iv值计算，而不管host的数据。

2. **Q：woe计算的时候，如果y在B，X在A，是如何处理的呢?**  
A: 会把y和1-y分别加密发送到A，然后A根据分箱，对每个箱的Y进行求和，把求和结果发回B，然后B再计算woe

3. **Q: FeatureBinningParam 的head_size参数具体意思是什么？**  
A: binning在做的时候是用的gk-summary算法，会选择性把数据排序压缩。因此会积累一个buffer，head size就是这个buffer的大小。

4. **Q: FATE有数据切分功能吗？**  
A: 目前版本不提供数据切分，可以考虑先求交集，本地切分交集结果后再上传数据训练。数据切分相关功能请关注未来版本更新。

5. **Q: 分箱(binning)可以接受string类型的特征数据吗？**  
A: 现在binning还不接受str类型的数据，需要本地先转化成数字。

