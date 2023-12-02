在某些开发过程中，为了节省网络传输流量。可能存在一些动态的字段，如以下定义:

```java
public class Teacher {
   @MagicField(order = 1)
   private int sizeOfStucent;
   @MagicField(order = 2, dynamicSizeOf = "sizeOfStucent")
   private List<Student> students;
   
   // string 也支持变长哟
   @MagicField(order = 3)
   private int sizeOfName;
   // string 长度取 sizeOfName; 需要注意的是这里是字节数, 不是字符数
   @MagicField(order = 4, dynamicSizeOf = "sizeOfName")
   private String name;
}
```
在以上结构中, students 是不确定(变长的)。
此时，可以指定 `students` 大小由 第一个字段 `sizeOfStucent`来确定。
这样在解析的时候就可以拿到`students`的成员个数了。

但是需要注意以下几点：
* dynamicSizeOf 序列化时， 引用值为真实序列化个数。
* 对象序列化字节时，如果 `sizeOfStucent>0 && students.size() > 0`, 框架会使用 `sizeOfStucent` 属性值序列化, 多的元素将会被移除
* dynamicSizeOf 属性 和 size属性 不能并存
* dynamicSizeOf 可以使用在 list, array, string 这三种数据类型中
* dynamicSizeOf 引用的字段类型仅能为 `byte, short, int, UNumber`, 它们分别为 1字节,2字节,4字节和自定义字节数。
* dynamicSizeOf 不可引用其他类中的字段, 仅能引用当前类字段且字段声明顺序必须位于当前字段前。

实际序列化举例：
* 如果 `sizeOfStucent=0 && students.size() > 1`, 框架将不会序列化任何对象
* 如果 `sizeOfStucent=1 && students.size() > 2`, 框架将序列化一个对象
* 如果 `sizeOfStucent=3 && students.size() = 1`, 框架将序列化一个对象, 另外2个将会将数据区填充为0x00
* 如果 `sizeOfStucent=Integer.MAX && students.size() = 0`, 若可用内存不足, 框架将会抛出OOM异常.

