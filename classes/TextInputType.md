# TextInputType

[参考](https://api.flutter.dev/flutter/services/TextInputType-class.html)

构造函数

```dart
TextInputType.numberWithOptions({
  bool signed: false,
  bool decimal: false
})
```

参数 & 属性

- decimal → bool<br>*是否是十进制的*
- index → int<br>*枚举值索引*
- signed → bool<br>*该号码已签名，在开始时允许正号或负号*

方法

- toJson() → Map<String, dynamic>
- toString() → String

常量

0. TextInputType.text<br>*文本*
1. TextInputType.multiline<br>*多行*
2. TextInputType.number<br>*数字*
3. TextInputType.phone<br>*电话*
4. TextInputType.datetime<br>*日期*
5. TextInputType.emailAddress<br>*电邮*
6. TextInputType.url<br>*网址*
7. TextInputType.values<br>*返回所有枚举值的列表*
