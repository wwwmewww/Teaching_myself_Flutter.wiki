# Duration

[参考]()

构造函数

```dart
Duration({
  int days: 0, //天
  int hours: 0, //时
  int minutes: 0, //分
  int seconds: 0, //秒
  int milliseconds: 0, //毫秒
  int microseconds: 0, //微秒
})
//例:
Duration fastestMarathon = new Duration(hours:2, minutes:3, seconds:2);
```

参数 & 属性

- inDays → int<br>*天*
- inHours → int<br>*时*
- inMinutes → int<br>*分*
- inSeconds → int<br>*秒*
- inMilliseconds → int<br>*毫秒*
- inMicroseconds → int<br>*微秒*
- isNegative → bool<br>*是否负数*

常量
- zero → const Duration<br>*归零* ```const Duration(seconds: 0)```
- microsecondsPerMillisecond → const int<br>*微秒/毫秒* ```1000```
- microsecondsPerSecond → const int<br>*微秒/秒* ```microsecondsPerMillisecond * millisecondsPerSecond```
- microsecondsPerMinute → const int<br>*微秒/分* ```microsecondsPerSecond * secondsPerMinute```
- microsecondsPerHour → const int<br>*微秒/时* ```microsecondsPerMinute * minutesPerHour```
- microsecondsPerDay → const int<br>*微秒/天* ```microsecondsPerHour * hoursPerDay```
- millisecondsPerSecond → const int<br>*毫秒/秒* ```1000```
- millisecondsPerMinute → const int<br>*毫秒/分* ```millisecondsPerSecond * secondsPerMinute```
- millisecondsPerHour → const int<br>*毫秒/时* ```millisecondsPerMinute * minutesPerHour```
- millisecondsPerDay → const int<br>*毫秒/天* ```millisecondsPerHour * hoursPerDay```
- secondsPerMinute → const int<br>*秒/分* ```60```
- secondsPerHour → const int<br>*秒/时* ```secondsPerMinute * minutesPerHour```
- secondsPerDay → const int<br>*秒/天* ```secondsPerHour * hoursPerDay```
- minutesPerHour → const int<br>*分/时* ```60```
- minutesPerDay → const int<br>*分/天* ```minutesPerHour * hoursPerDay```
- hoursPerDay → const int<br>*时/天* ```24```

方法

- abs() → Duration<br>*绝对值*
- compareTo(Duration other) → int<br>*值相等反 0*
- toString() → String<br>*转字符串*
