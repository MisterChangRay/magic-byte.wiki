1. 什么是Magic-Byte

在平时的项目开发中，特别是涉及到物联网对接或者自定义协议的开发。开发者不免的就陷入到对象的序列化/反序列化中。 严重影响开发效率。
此项目针对于JAVA项目中的对象自定义序列化；
比如下面的一段代码：
```java
public class Student {
    private String name;
    private int length;
    private List<Long> phones;
    private byte age;
    // getter and setter ...
}

```

当我们定义好传输对象。和具体传输细节后。
我们需要将每个字段都按照协议解析到字节数组中。 如下

```java
byte bytes[] = new byte[] {name_bytes, length_bytes, phones_bytes, age};
```

然后再打包发送出数据, 在解码过程中 还需要处理以下问题:
* 字节转换处理
* 大小端处理
* 空值,默认值处理
* 数组溢出处理
* 数组填充对齐处理

这些问题其实就是一个又一个的IF/ELSE, 它们到处充斥在代码中。显得臃肿。

但如果引入 `Magic-Byte` 一切都会变得很简单。
我们需要在对象定义时同时描述字段使用字节数量，上面代码将会定义如下：
```java
@MagicClass(autoTrim = true)
public class Student {
    // 普通数据, 字符串长度为 10
    @MagicField(order = 1, size = 10)
    private String name;
    // 普通数据, 整数, 此字段决定后续 phones 字段长度
    @MagicField(order = 2)
    private int length;
    // 此List并未直接指定大小, 大小由 length 字段决定
    @MagicField(order = 3, dynamicSizeOf = 2)
    private List<Long> phones;
    @MagicField(order = 4)
    private byte age;
    // getter and setter ...
}
```
在进行序列化和反序列化时,只需要简单使用以下方法:
```java
void main() {
    Student student1 = new Student();
    byte[] bytes = MagicByte.unpack(student); // 对象转换为字节数组
    Student student2 = MagicByte.pack(bytes, School.class); // 字节数组转换为对象
}
```
怎么样，是不是很简单！~
