在某些开发过程中，为了节省网络传输流量。可能存在一些动态的字段，如以下定义:

```java
public class Teacher {
   @MagicField(order = 1)
   private int sizeOfStucent;
   @MagicField(order = 2, dynamicSizeOf = 2)
   private List<Student> students;
}
```
在传输时, students 是不确定的。
所以这个时候，可以指定 `students` 大小由 第一个字段 `sizeOfStucent`来确定。
这样在解析的时候就会很明确学生个数啦。

但是需要注意以下几点：
* 对象序列化字节时，如果 `sizeOfStucent=0 && students.size() > 0`, 框架会自动设置列表大小到 `sizeOfStucent` 属性
* 对象序列化字节时，如果 `sizeOfStucent>0 && students.size() > 0`, 框架会使用 `sizeOfStucent` 属性值序列化, 多的元素将会被移除
* dynamicSizeOf属性 和 size属性 不能并存
* dynamicSizeOf 可以使用在 list, array, string 这三种数据类型中