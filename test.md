[toc]

# 启动页：解决App启动白屏
## android
1. 打开文件 "/android/app/src/main/res/drawable/launch_background.xml"
	```
	<?xml version="1.0" encoding="utf-8"?>
	<!-- Modify this file to customize your launch splash screen -->
	<layer-list xmlns:android="http://schemas.android.com/apk/res/android">
		<item android:drawable="@android:color/white" />

		<!-- You can insert your own image assets here -->
		<!-- <item>
			<bitmap
				android:gravity="center"
				android:src="@mipmap/launch_image" />
		</item> -->
		//添加图片splash_bg
		<item android:drawable="@mipmap/splash_bg" />
	</layer-list>
	```
2. 在 "/android/app/src/main/res/" 下，在对应的文件夹下加入图片
![android_01](images/test_android_01.png)

## ios
1. ios系统比较简单,使用xcode打开项目ios工程，选择Assets.xcassets/LaunchImage.imageset，然后根据提示拖入对应的启动图片
![ios_01](images/test_ios_01.png)


## 参考
[Flutter实现启动页、闪屏广告页、引导页](https://www.jianshu.com/p/c80fca757bb2?tdsourcetag=s_pctim_aiomsg)<br>
[Flutter轻松入门（五）-- 启动界面](https://www.jianshu.com/p/41bd9cb66c79)

# 引导页


# Provider 状态管理
## 新建Model
```
class Counter with ChangeNotifier {
  int _count = 0;
  int get count => _count;

  void increment() {
    _count++;
    notifyListeners();
  }
}
```

## MultiProvider
```
class MyApp extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return MultiProvider(
      providers: [
        ChangeNotifierProvider(builder: (_) => Counter()),
      ],
      child: Consumer<Counter>(
        builder: (context, counter, _) {
          return MaterialApp(
            supportedLocales: const [Locale('en')],
            localizationsDelegates: [
              DefaultMaterialLocalizations.delegate,
              DefaultWidgetsLocalizations.delegate,
              _ExampleLocalizationsDelegate(counter.count),
            ],
            home: const MyHomePage(),
          );
        },
      ),
    );
  }
}

Provider.of<Counter>(context, listen: false).increment();
final counter = Provider.of<Counter>(context);
counter.count;
counter.increment()
```
