# 路由

## MaterialPageRoute

```dart
MaterialPageRoute({
  @required WidgetBuilder builder,
  RouteSettings settings,
  bool maintainState: true,
  bool fullscreenDialog: false
})
```

参数 & 属性

- builder → WidgetBuilder
- settings → RouteSettings
- maintainState → bool
- fullscreenDialog → bool
- barrierLabel → String
- barrierColor → [Color](/classes/Color)
- barrierDismissible → bool
- transitionDuration → Duration
- animation → Animation\<double>
- controller → AnimationController
- canPop → bool
- popped → Future\<T>
- finishedWhenPopped → bool
- completed → Future\<T>
- currentResult → T
- isActive → bool
- isCurrent → bool
- isFirst → bool
- navigator → NavigatorState
- offstage ↔ bool
- opaque → bool
- overlayEntries → List\<OverlayEntry>
- secondaryAnimation → Animation\<double>
- semanticsDismissible → bool
- subtreeContext → BuildContext
- willHandlePopInternally → bool

方法

- buildPage(BuildContext context, Animation\<double> animation, Animation\<double> secondaryAnimation) → Widget
- buildTransitions(BuildContext context, Animation\<double> animation, Animation\<double> secondaryAnimation, Widget child) → Widget
- canTransitionFrom(TransitionRoute previousRoute) → bool
- canTransitionTo(TransitionRoute nextRoute) → bool

继承方法

- addLocalHistoryEntry(LocalHistoryEntry entry) → void
- addScopedWillPopCallback(WillPopCallback callback) → void
- changedExternalState() → void
- changedInternalState() → void
- createAnimation() → Animation\<double>
- createAnimationController() → AnimationController
- createOverlayEntries() → Iterable\<OverlayEntry>
- didChangeNext(Route nextRoute) → void
- didChangePrevious(Route previousRoute) → void
- didComplete(T result) → void
- didPop(T result) → bool
- didPopNext(Route nextRoute) → void
- didPush() → TickerFuture
- didReplace(Route oldRoute) → void
- dispose() → void
- install(OverlayEntry insertionPoint) → void
- removeLocalHistoryEntry(LocalHistoryEntry entry) → void
- removeScopedWillPopCallback(WillPopCallback callback) → void
- setState(VoidCallback fn) → void
- willPop() → Future\<RoutePopDisposition>
