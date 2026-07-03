## SDK 升级说明
如果您当前集成的 SDK 版本低于 HBuilderX 版本，但是功能都正常的话可以选择不升级 SDK，按照这个 [文档](https://ask.dcloud.net.cn/article/35627) 添加配置可以屏蔽版本不一致的弹窗提示，框架正常情况都是向下兼容的，您也可以查看一下更新日志考虑是否升级 SDK； 如果要升级可以更新离线sdk包下Bundles、inc、Libs目录下的文件。

## 注意事项
**功能模块中的依赖库需要依赖基础模块的库，更新SDK版本时，需要将使用到的基础库和功能模块的依赖库及资源文件统一升级，如果仅升级部分库可能会导致版本不一致出现问题；建议做法，将 SDK 整个放到工程路径下，添加依赖库或文件的时候通过 `选择本地文件的方式`添加，下次升级的时候直接整个覆盖SDK目录即可，避免每次都需要单独去挑选所依赖的库；**

**SDK目录下的 /SDK/Bundles/PandoraApi.bundle/feature.plist，如果之前有修改过需要开发者自行备份,升级完SDK再次覆盖此文件,避免升级造成部分功能异常**

**离线SDK更新后编译报错，可根据报错信息查看离线相关模块依赖库是否有更新**

**若使用百度网盘下载后解压失败，请使用和彩云下载**


## iOS 离线SDK - 正式版

### 2026年07月02日发布——HBuilderX（5.14.2026070214）

[和彩云](https://yun.139.com/shareweb/#/w/i/2w2KJeeWGEkpl)

[百度网盘，提取码: a6sb](https://pan.baidu.com/s/1B5bLwMcEQ3P6LRSgl4tQ3g?pwd=a6sb)

* 修复 vue2 项目在 iOS 26.4 之后有概率启动白屏 [文档](https://ask.dcloud.net.cn/question/218144)
* 修复 iOS26以上版本横屏 rpx 计算错误的Bug [详情](https://ask.dcloud.net.cn/question/215260)

[历史版本，提取码: ax9u](https://pan.baidu.com/s/1TqY4qqbi6xhKenOVECRbkw?pwd=ax9u)

[历次更新日志](update_history_iOS_release.md)


## iOS 离线SDK - Alpha版

### 2026年06月26日发布——HBuilderX（5.14.2026062614-alpha）

[和彩云](https://yun.139.com/shareweb/#/w/i/2w2KLMr8X33xn)

[百度网盘，提取码: bqch](https://pan.baidu.com/s/1zLstxvbj_QWFX03lSAfIVQ?pwd=bqch)

* 修复 vue2 项目在 iOS 26.4 之后有概率启动白屏 [文档](https://ask.dcloud.net.cn/question/218144)

[历史版本，提取码: axgu](https://pan.baidu.com/s/1sMqsBL9I-4y0rqf2ZQ0VTw?pwd=axgu)

[历次更新说明](update_history_iOS_alpha.md)
