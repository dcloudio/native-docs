## Android 离线SDK - 正式版

1. **注意：HBuilderX 3.7.6版本开始，微信、支付宝、高德改为线上依赖，涉及到的模块有：微信支付、微信登录、微信分享、支付宝支付、高德地图、高德定位，涉及上述功能的App请参考文档重新集成。**
2. **注意：HBuilderX 3.2.5版本之后适配了AndroidX，升级时需要参考文档重新配置**
3. **注意：HBuilderX 4.44版起，需要升级webview版本到1.5.0，如果遇到白屏问题可以参考[文档](/AppDocs/FAQ/android.md)配置。**

### 2025年11月04日发布——HBuilderX（4.84.2025110307）

[百度云](https://pan.baidu.com/s/1AFjLggD7g6ue0iKgZ8yVyA?pwd=jrrb)，提取码: jrrb

[和彩云](https://caiyun.139.com/m/i?115CnrGgpdvQS)，提取码: Wq8j

* 更新uni-app离线打包支持，需使用HBuilderX（4.84.2025110307）版本生成本地打包App资源。
* 新增 支持贴片视频广告 [文档](https://uniapp.dcloud.net.cn/uni-ad/ad-video-component.html)
* 修复 chooseLocation 在腾讯地图上缺少定位图标及选点图标的Bug [详情](https://ask.dcloud.net.cn/question/213494)
* 修复 uni.getVideoInfo、uni.CompressVideo 可能不支持 uni.chooseMedia 返回路径的Bug
* 修复 调用 uni.chooseLocation 导致网络请求 UserAgent 异常的Bug [详情](https://ask.dcloud.net.cn/question/211788)
* 修复 在部分设备设置为定时切换显示模式时，获取的暗黑模式信息不准确的Bug [详情](https://issues.dcloud.net.cn/pages/issues/detail?id=19922)
* 新增 uni-ad模块 国外广告 支持 AppLovin 渠道
* 更新 uni-ad 腾讯优量汇SDK Android为 4.660.1530 版；快手广告和快手内容联盟SDK Android为 4.9.20.1 版；穿山甲&GroMore SDK Android为 7.1.3.2 版；Sigmob广告联盟SDK Android为 4.24.7 版；章鱼广告SDK Android为 2.5.10.5 版；泛连广告SDK Android为 2.8.8 版；华夏乐游SDK Android为 3.14.9 版；AdScope倍孜广告SDK Android为 5.2.2.0 版；Google AdMob SDK Android 为 24.6.0 版；Mintegral SDK Android为 16.9.91.1 版；Pangle SDK Android为 7.6.0.3 版；Unity SDK Android为 4.16.1 版；Liftoff SDK Android为 7.5.1.0 版；InMobi SDK Android为 10.8.7.1 版；IronSource SDK Android为 9.0.0.0 版；支持双十一预算
* 适配 Google Play 要求应用支持 16KB 内存页面大小 [详情](https://uniapp.dcloud.net.cn/tutorial/android-16kb.html)
* 适配 Android16系统，解决应用会被底部系统导航栏遮挡、返回事件不触发等问题
* 更新 分享/登录模块使用的 QQ SDK 为 3.5.17.3 版；分享/支付模块使用的 支付宝 SDK 为 15.8.38 版；定位模块使用的 腾讯定位 SDK 为 7.6.1.3 版
* 修复 UniPush 在部分高版本设备不会弹出通知权限的Bug

[历史版本](https://pan.baidu.com/s/1ZYxRVH23EbldPQqOxx21HQ?pwd=wk4i)

[历史更新日志](/AppDocs/download/historyRelease/androidRelease.md)

## Android 离线SDK - Alpha版

### 2025年11月28日发布——HBuilderX（4.87.2025112602-alpha）

[百度云](https://pan.baidu.com/s/1IQDhk2MhPf8AG9eXxfnGew?pwd=929t) ，提取码: 929t

[和彩云](https://caiyun.139.com/m/i?115CnrGjAyY22)，提取码: QNcU

* 更新uni-app离线打包支持，需使用HBuilderX（4.87.2025112602-alpha）版本生成本地打包App资源。
* 修复 录音功能在某些启用16KB模式的设备无法正常使用的Bug
* 修复 4.81版本引发的 uni.chooseImage 设置 crop 属性之后图片裁剪可能不生效的Bug [详情](https://ask.dcloud.net.cn/question/215441)

[历史版本](https://pan.baidu.com/s/1KtOCtMZJSgfAayHNjTpdTg?pwd=4hvi)

[历史更新日志](/AppDocs/download/historyRelease/androidAlpha.md)
