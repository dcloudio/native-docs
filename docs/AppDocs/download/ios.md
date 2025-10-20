## SDK 升级说明
如果您当前集成的 SDK 版本低于 HBuilderX 版本，但是功能都正常的话可以选择不升级 SDK，按照这个 [文档](https://ask.dcloud.net.cn/article/35627) 添加配置可以屏蔽版本不一致的弹窗提示，框架正常情况都是向下兼容的，您也可以查看一下更新日志考虑是否升级 SDK； 如果要升级可以更新离线sdk包下Bundles、inc、Libs目录下的文件。

## 注意事项
**功能模块中的依赖库需要依赖基础模块的库，更新SDK版本时，需要将使用到的基础库和功能模块的依赖库及资源文件统一升级，如果仅升级部分库可能会导致版本不一致出现问题；建议做法，将 SDK 整个放到工程路径下，添加依赖库或文件的时候通过 `选择本地文件的方式`添加，下次升级的时候直接整个覆盖SDK目录即可，避免每次都需要单独去挑选所依赖的库；**

**SDK目录下的 /SDK/Bundles/PandoraApi.bundle/feature.plist，如果之前有修改过需要开发者自行备份,升级完SDK再次覆盖此文件,避免升级造成部分功能异常**

**离线SDK更新后编译报错，可根据报错信息查看离线相关模块依赖库是否有更新**

**若使用百度网盘下载后解压失败，请使用和彩云下载**


## iOS 离线SDK - 正式版

### 2025年08月21日发布——HBuilderX（4.76.2025082103）

[和彩云，提取码: gspb](https://caiyun.139.com/w/i/2prAJf7Zont2q)

[百度网盘，提取码: wtyd](https://pan.baidu.com/s/1xWqGc4APhGee11f7hx8Baw?pwd=wtyd)

* 更新 微信SDK 为 2.0.5 版
* 修复 API createIntersectionObserver 无法监听组件根节点的 Bug [详情](https://ask.dcloud.net.cn/question/209795)
* 修复 API createInnerAudioContext 设置 sessionCategory 不生效的 Bug [详情](https://ask.dcloud.net.cn/question/209800)

[历史版本，提取码: ax9u](https://pan.baidu.com/s/1TqY4qqbi6xhKenOVECRbkw?pwd=ax9u)

[历次更新日志](update_history_iOS_release.md)


## iOS 离线SDK - Alpha版

### 2025年10月17日发布——HBuilderX（4.83.2025101713-alpha）

[和彩云，提取码: g6r9](https://caiyun.139.com/w/i/2qidY79qqqCc2)

[百度网盘，提取码: yxvr](https://pan.baidu.com/s/13vmWFg-lUBSzZsSkibxWWw?pwd=yxvr)

* 更新 适配 uni.getDeviceInfo 返回的 deviceModel 支持 iPhone 17、iPhone 17 Pro、iPhone17ProMax、iPhoneAir 等设备型号
* 修复 4.81 引发的 video 组件 在 nvue 页面使用后返回可能引发崩溃的Bug[详情](https://ask.dcloud.net.cn/question/214338)
* 更新 uni-ad 快手广告和快手内容联盟SDK 为 4.9.20.1 版；穿山甲&GroMore SDK 为 7.2.0.0 版；Sigmob广告联盟SDK 为 4.20.3 版；百度百青藤广告SDK 为 10.02 版；章鱼广告SDK 为 2.5.10.10 版；泛连广告SDK为 2.8.8.0.0 版；华夏乐游SDK 为 2.16.0 版；支持双十一预算

[历史版本，提取码: axgu](https://pan.baidu.com/s/1sMqsBL9I-4y0rqf2ZQ0VTw?pwd=axgu)

[历次更新说明](update_history_iOS_alpha.md)
