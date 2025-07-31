## SDK 升级说明
如果您当前集成的 SDK 版本低于 HBuilderX 版本，但是功能都正常的话可以选择不升级 SDK，按照这个 [文档](https://ask.dcloud.net.cn/article/35627) 添加配置可以屏蔽版本不一致的弹窗提示，框架正常情况都是向下兼容的，您也可以查看一下更新日志考虑是否升级 SDK； 如果要升级可以更新离线sdk包下Bundles、inc、Libs目录下的文件。

## 注意事项
**功能模块中的依赖库需要依赖基础模块的库，更新SDK版本时，需要将使用到的基础库和功能模块的依赖库及资源文件统一升级，如果仅升级部分库可能会导致版本不一致出现问题；建议做法，将 SDK 整个放到工程路径下，添加依赖库或文件的时候通过 `选择本地文件的方式`添加，下次升级的时候直接整个覆盖SDK目录即可，避免每次都需要单独去挑选所依赖的库；**

**SDK目录下的 /SDK/Bundles/PandoraApi.bundle/feature.plist，如果之前有修改过需要开发者自行备份,升级完SDK再次覆盖此文件,避免升级造成部分功能异常**

**离线SDK更新后编译报错，可根据报错信息查看离线相关模块依赖库是否有更新**

**若使用百度网盘下载后解压失败，请使用和彩云下载**


## iOS 离线SDK - 正式版

### 2025年07月11日发布——HBuilderX（4.75.2025071105）

[和彩云，提取码: 1vw2](https://caiyun.139.com/w/i/2oxwEg6d3wikw)

[百度网盘，提取码: kint](https://pan.baidu.com/s/1dMd1hq0UP46-ShM-H3lMBQ?pwd=kint)

* 新增 支持配置嵌入 Watch App  [文档](https://uniapp.dcloud.net.cn/tutorial/app-nativeresource-ios.html#watchapp)
* 修复 vue2 上使用 uni.addInterceptor 拦截切换 tabbar 异常 的 Bug [详情](https://ask.dcloud.net.cn/question/147649)
* 修复使用 createMapContext 相关方法失效的 Bug [详情](https://ask.dcloud.net.cn/question/209825)
* 修复 vue3 cli 项目 nvue 页面可能编译失败的Bug [详情](https://ask.dcloud.net.cn/question/210084)

[历史版本，提取码: ax9u](https://pan.baidu.com/s/1TqY4qqbi6xhKenOVECRbkw?pwd=ax9u)

[历次更新日志](update_history_iOS_release.md)


## iOS 离线SDK - Alpha版

### 2025年07月31日发布——HBuilderX（4.76.2025073103-alpha）

[和彩云，提取码: qvag](https://caiyun.139.com/w/i/2oRh9SSdVGxde)

[百度网盘，提取码: atp6](https://pan.baidu.com/s/15zAEO1wSL3Lct9aKY6REzw?pwd=atp6)

* 更新 微信SDK 为 2.0.5 版

[历史版本，提取码: axgu](https://pan.baidu.com/s/1sMqsBL9I-4y0rqf2ZQ0VTw?pwd=axgu)

[历次更新说明](update_history_iOS_alpha.md)
