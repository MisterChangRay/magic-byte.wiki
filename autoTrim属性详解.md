2.1.0版本新增属性

此属性和 `dynamicSizeOf` 属性相同， 用于节省传输流量。 
此属性用于兼容一些老的报文协议。一般不建议使用此属性。且此属性仅能适用于`String`, `Array`, `List`

```java
public class Teacher {
   @MagicField(order = 1)
   private int sizeOfStucent;
   @MagicField(order = 2, dynamicSizeOf = 2)
   private List<Student> students;
   @MagicField(order = 3)
   private int name;
}
```

如上定义的数据结构, `students` 数量取决于 `sizeOfStucent` 属性。 这样也是最为推荐的数据报文定义方式。

但是上面的 `sizeOfStucent` 属性在某些情况下其实可以忽略。 
     如当 Student 对象中所有属性都是定长字段时, 其实可以通过总字节数倒推出 students 成员数量。
     即：`students` 属性成员数量 = (总字节数 - 属性`sizeOfstucent`字节数 - 属性`name`字节数) / 单个`Student`属性字节数

此时可以定义为以下结构:
```java
public class Teacher {
   @MagicField(order = 1)
   private int id;
   // 自动裁剪和包装, 此字段成员数最大 5 个
   @MagicField(order = 2, autoTrim = 2, size = 5)
   private List<Student> students;
   @MagicField(order = 3)
   private int name;
}
```
上述结构含义为, `students` 最大成员 5 个, 并且序列化时自动裁剪；并且在反序列化时倒推出成员数。
