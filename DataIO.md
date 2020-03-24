此处会列出算法中DataIO模块的常见问题以及相应的注意事项和解决方案。

# 常见问题

1. **Q: 如何查看dtable数据**  
A: 可以通过dtable的collect接口把所有数据拉到本地，也可以调用first接口，直接查看第一条。详情请查看doc下的[session文档](https://github.com/FederatedAI/FATE/tree/master/doc/api/session_api.md). 
如果table里面是instance需要查看详细数据，需要调取.features查看，例如：table.first()[1].features.
