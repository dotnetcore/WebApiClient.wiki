### 2018/01/18
* 基于Middleware思想开发KeyValueFormatter，每个转换类型器当作一个Middleware
* ApiActionContext增加Tags属性，以支持用户保存附加数据

### 2018/01/21
* 增加[IgnoreWhenNullAttribute]的属性特性
* 所有DataAnnotation特性均可配置FormatScope
* 参数特性可配置IgnoreWhenNull属性值
* FormField和MulitpartText增加IgnoreWhenNull属性
* 内部类的性能优化

### 2018/01/23
* 发现win7下netcore20使用请求压缩选项性能会下降3倍

### 2018/03
* 高单元测试覆盖率
* 迁移到.netcore社区组织

### 2018/04
* 支持.net core2.1的SocketsHttpHandler

### 2018/05
* 支持编译时插入代理IL，支持更广泛的平台开发