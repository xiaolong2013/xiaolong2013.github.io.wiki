## 文档一 [Flutter 入门.pdf](https://github.com/xiaolong2013/xiaolong2013.github.io/files/9605695/Flutter.pdf)\
## 文档二 [0.flutter概论.md](https://github.com/xiaolong2013/xiaolong2013.github.io/files/9605750/0.flutter.md)
## FlutterBoost 的升级
虽然开源社区很活跃， star 很多，使用者也很多，但 FlutterBoost 离优秀的开源项目还很远。FlutterBoost 的问题
存在的问题

稳定性每次 Flutter 发布一个 stable 版本，开发者会来问我， FlutterBoost 针对新版本适配了没有？他们准备升级新版本，需要 FlutterBoost 能适配最新版本。而我每次都要针对新版本拉2个新分支（ Androidx 和 Support 分支），进行适配。时间长了，会产生很多分支，这个给分支管理带来很大的成本，比如在某个分支上修复的 issue 要同步到其他分支，一不小心就会遗漏同步。
社区的 issue 没有收敛的趋势。
设计过于复杂，概念太多。这让一个新手看 FlutterBoost 的代码很吃力。
这些问题促使我们重新梳理设计，为了彻底解决这些顽固的问题，我们做一次大升级，我们把这次升级命名为 FlutterBoost 3.0（上一次升级是2.0）

Flutter Boost 3.0做了什么
针对上述问题，我们做了几个事项：

不侵入引擎，兼容 Flutter 的各种版本，Flutter sdk 的升级不需要再升级 FlutterBoost ，极大降低升级成本。
不区分 Androidx 和 Support 分支。
简化架构和接口，和 FlutterBoost2.0 比，代码减少了一半。
双端统一，包括接口和设计上的统一。
支持打开 Flutter 页面，不再打开容器场景。
页面生命周期变化通知更方便业务使用。
解决了2.0中的遗留问题，例如， Fragment 接入困难、页面关闭后不能传递数据、 dispose 不执行，内存占用过高等。