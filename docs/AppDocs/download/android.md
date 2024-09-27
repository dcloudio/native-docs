## Android 离线SDK - 正式版

1. **注意：HBuilderX 3.7.6版本开始，微信、支付宝、高德改为线上依赖，涉及到的模块有：微信支付、微信登录、微信分享、支付宝支付、高德地图、高德定位，涉及上述功能的App请参考文档重新集成。**
2. **注意：HBuilderX 3.2.5版本之后适配了AndroidX，升级时需要参考文档重新配置**

### 2024年09月27日发布——HBuilderX（4.28.2024092502）

[百度云](https://pan.baidu.com/s/1AFjLggD7g6ue0iKgZ8yVyA?pwd=jrrb)，提取码: jrrb

[和彩云](https://caiyun.139.com/m/i?115CnrGgpdvQS)，提取码: Wq8j

* 更新uni-app离线打包支持，需使用HBuilderX（4.28.2024092502）版本生成本地打包App资源。
* 更新 SoLoader SDK 为 0.10.5 版，解决因 SoLoader 版本低可能无法通过 GooglePlay 审核的问题 详情
* 修复 合规检测可能报 com.taobao.weex SDK 收集设备“AndroidID” 的Bug 详情
* 修复 uni.chooseImage 选择拍摄可能会多次申请相机权限的Bug 详情
* 修复 4.12版本引发的 部分场景下低版本webview语法错误的Bug 详情
* 新增 uni-AD模块 支持 Octopus章鱼移动广告 和 AdScope倍孜广告 文档
* 更新 uni-AD模块 Google AdMob SDK 为 23.2.0 版；Pangle SDK 为 6.2.0.0 版
* 更新 云端打包环境 compileSdk 为 34、buildToolsVersion 为 34.0.0 、 Gradle 为 8.5 版、Android Gradle 插件为 8.2.2 版、JDK 为 Amazon corretto 17.0.12.7.1 版 文档
* 修复 部分小米设备启动应用立即申请发送通知权限，解决小米商城审核问题 详情
* 修复 高德地图可能被检测报频繁采集数据，解决vivo商城审核问题 详情
* 修复 设置 targetSdkVersion 大于等于 29 时自定义启动图可能显示异常的Bug 详情
* 修复 UniPush 使用的个推消息推送 SDK 默认获取应用列表、位置相关信息可能导致无法通过合规检测的Bug

[历史版本](https://pan.baidu.com/s/1ZYxRVH23EbldPQqOxx21HQ?pwd=wk4i)

[历史更新日志](/AppDocs/download/historyRelease/androidRelease.md)


## Android 离线SDK - Alpha版

### 2024年09月23日发布——HBuilderX（4.28.2024092105-alpha）

[百度云](https://pan.baidu.com/s/1IQDhk2MhPf8AG9eXxfnGew?pwd=929t) ，提取码: 929t

[和彩云](https://caiyun.139.com/m/i?115CnrGjAyY22)，提取码: QNcU

* 更新uni-app离线打包支持，需使用HBuilderX（4.28.2024092105-alpha）版本生成本地打包App资源。

[历史版本](https://pan.baidu.com/s/1KtOCtMZJSgfAayHNjTpdTg?pwd=4hvi)

[历史更新日志](/AppDocs/download/historyRelease/androidAlpha.md)
