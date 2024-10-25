## Android 离线SDK - 正式版

1. **注意：HBuilderX 3.7.6版本开始，微信、支付宝、高德改为线上依赖，涉及到的模块有：微信支付、微信登录、微信分享、支付宝支付、高德地图、高德定位，涉及上述功能的App请参考文档重新集成。**
2. **注意：HBuilderX 3.2.5版本之后适配了AndroidX，升级时需要参考文档重新配置**

### 2024年10月08日发布——HBuilderX（4.29.2024093009）

[百度云](https://pan.baidu.com/s/1AFjLggD7g6ue0iKgZ8yVyA?pwd=jrrb)，提取码: jrrb

[和彩云](https://caiyun.139.com/m/i?115CnrGgpdvQS)，提取码: Wq8j

* 更新uni-app离线打包支持，需使用HBuilderX（4.29.2024093009）版本生成本地打包App资源。

[历史版本](https://pan.baidu.com/s/1ZYxRVH23EbldPQqOxx21HQ?pwd=wk4i)

[历史更新日志](/AppDocs/download/historyRelease/androidRelease.md)


## Android 离线SDK - Alpha版

### 2024年10月25日发布——HBuilderX（4.31.2024102414-alpha）

[百度云](https://pan.baidu.com/s/1IQDhk2MhPf8AG9eXxfnGew?pwd=929t) ，提取码: 929t

[和彩云](https://caiyun.139.com/m/i?115CnrGjAyY22)，提取码: QNcU

* 更新uni-app离线打包支持，需使用HBuilderX（4.31.2024102414-alpha）版本生成本地打包App资源。
* 新增 API uni.getLocation 支持腾讯定位 [详情](https://uniapp.dcloud.net.cn/tutorial/app-geolocation.html#tencent)
* 新增 地图组件、chooseLocation、openLocation 支持使用腾讯地图 [详情](https://uniapp.dcloud.net.cn/component/map.html)
* 修复 4.25版本引发的 vue3项目 页面组件setup情况下子组件无法通过$root.$scope获取getAppWebview的Bug [详情](https://ask.dcloud.net.cn/question/199111)
* 修复 targetsdkVersion 设置大于等于33 webview 深色模式不生效的Bug [详情](https://ask.dcloud.net.cn/question/198181)
* 修复 部分横屏设备上二级页面显示可能不全的Bug [详情](https://ask.dcloud.net.cn/question/166536)
* 新增 uni-AD模块 国外广告 支持 Meta、Unity、Liftoff、inmobi、IronSource、Mintegral 等渠道（暂未开放，有需求的开发者在uniad的im群中申请）
* 更新 uni-AD模块 腾讯优量汇SDK Android为 4.603.1473 版；快手广告和快手内容联盟SDK Android为 3.3.69 版；穿山甲&GroMore SDK Android为 6.4.1.6 版；Sigmob广告联盟SDK Android为 4.19.5 版；Octopus章鱼移动广告SDK Android为 1.6.1.6 版；
* 新增 uni-AD模块 国内广告支持 泛连、聚力阅盟 等渠道
* 新增 云端打包支持 aaptOptions 配置 [文档](https://uniapp.dcloud.net.cn/collocation/manifest-app.html#aaptoptions)
* 更新 登录模块 Facebook SDK 为 17.0.2 版，解决误删`com.google.android.gms.permission.AD_ID`权限的Bug
* 更新 UniPush 谷歌渠道 使用的个推 SDK 为 4.4.3.13 版，解决部分Android14设备无法拉起应用的Bug
* 修复 UniPush 使用的个推消息推送 SDK 默认获取IMSI、关联启动应用导致无法通过合规检测的Bug

[历史版本](https://pan.baidu.com/s/1KtOCtMZJSgfAayHNjTpdTg?pwd=4hvi)

[历史更新日志](/AppDocs/download/historyRelease/androidAlpha.md)
