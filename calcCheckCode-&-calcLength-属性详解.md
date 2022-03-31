V2.1.0新增属性

这两个属性都是为了解决字节长度自动赋值设计的。 
在序列化时, `magic-byte` 将会进行以下操作:
- 自动将总字节数填充于 `calcLength = true` 的属性中
- 自动调用校验和计算函数, 并将结果填充于 `calcCheckCode = true` 的属性中

在反序列化且类启用严格模式`strict=true`时, `magic-byte`将会进行以下操作:
- 校验 `calcLength = true` 的值, 如不匹配则抛出 `InvalidLengthException`
- 校验 `calcCheckCode = true` 的值, 如不匹配则抛出 `InvalidCheckCodeException`

代码示例:
```java
```