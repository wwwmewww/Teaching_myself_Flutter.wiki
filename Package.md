# Package

## Dart 引入导出

1. 导入 Dart 库<br>```import 'dart:math';```
2. 导入 pubspec.yaml 中的依赖第三方库<br>```import 'package:provider/provider.dart';```
3. 只导入库中某个<br>```import 'dart:math' show sum;```
4. 除了sum其余都导入<br>```import 'dart:math' hide sum;```
5. 导入路径包 base为flutter根目录<br>```import 'package:base/components/swiper.dart';```
6. 别名导入包<br>```import 'package:lib2/lib2.dart' as lib2;```
7. 延迟加载<br>```import 'package:greetings/hello.dart' deferred as hello;```
