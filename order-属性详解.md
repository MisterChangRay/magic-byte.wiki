类字段属性中的 `order` 声明将会影响字段序列化顺序。 这里值得区分的是, ordre 声明顺序 不等于字段定义顺序。 
事实上框架在解析完所有字段后将会自动将字段按照`order`字段进行排序。


其实最佳实践是：
虽然 `order`要求递增，但却是不必要求严格的 increment.
如以下定义:
```java
@MagicClass()
public class Student {
    @MagicField(order = 1, size = 10)
    private String name;
    @MagicField(order = 3)
    private long phone;
    @MagicField(order = 5, size = 3)
    private int[] bookids;
    // getter setter...
}
```
这里字段之间的`order`进行了间隔, 如 1, 3, 5, 7, 9。这样方便后期协议修改或者大字段拆分时使用。
