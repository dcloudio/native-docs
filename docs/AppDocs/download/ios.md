## SDK 升级说明
如果您当前集成的 SDK 版本低于 HBuilderX 版本，但是功能都正常的话可以选择不升级 SDK，按照这个 [文档](https://ask.dcloud.net.cn/article/35627) 添加配置可以屏蔽版本不一致的弹窗提示，框架正常情况都是向下兼容的，您也可以查看一下更新日志考虑是否升级 SDK； 如果要升级可以更新离线sdk包下Bundles、inc、Libs目录下的文件。

## 注意事项
**功能模块中的依赖库需要依赖基础模块的库，更新SDK版本时，需要将使用到的基础库和功能模块的依赖库及资源文件统一升级，如果仅升级部分库可能会导致版本不一致出现问题；建议做法，将 SDK 整个放到工程路径下，添加依赖库或文件的时候通过 `选择本地文件的方式`添加，下次升级的时候直接整个覆盖SDK目录即可，避免每次都需要单独去挑选所依赖的库；**

**SDK目录下的 /SDK/Bundles/PandoraApi.bundle/feature.plist，如果之前有修改过需要开发者自行备份,升级完SDK再次覆盖此文件,避免升级造成部分功能异常**

**离线SDK更新后编译报错，可根据报错信息查看离线相关模块依赖库是否有更新**

**若使用百度网盘下载后解压失败，请使用和彩云下载**


## iOS 离线SDK - 正式版

### 2024年11月28日发布——HBuilderX（4.36.2024112817）

[和彩云，提取码: Cgtk](https://caiyun.139.com/m/i?115CeOcamifOA)

[百度网盘，提取码: nxtp](https://pan.baidu.com/s/1FbaN3XzULDPY6yqhr5oedQ?pwd=nxtp)

* 更新 uni-AD模块 腾讯优量汇SDK为 4.15.10 版；快手广告和快手内容联盟SDK为 3.3.69 版；穿山甲&GroMore SDK为 6.4.1.0 版；Sigmob广告联盟SDK为 4.15.5 版；百度百青藤广告SDK iOS为 5.371 版；Google AdMob SDK 为 11.10.0 版；Pangle SDK为 6.2.0.8 版
* 新增 uni-AD模块 支持 章鱼广告联盟 渠道
* 新增 uni-AD模块 国外广告 支持 Meta、Unity、Liftoff、inmobi、IronSource、Mintegral 等渠道（暂未开放，有需求的开发者在uniad的im群中申请）
* 新增 API uni.getLocation 支持腾讯定位 [详情](https://uniapp.dcloud.net.cn/tutorial/app-geolocation.html#tencent)
* 新增 地图组件、chooseLocation、openLocation 支持使用腾讯地图 [详情](https://uniapp.dcloud.net.cn/component/map.html)
* 新增 uts插件支持Promise [文档](https://doc.dcloud.net.cn/uni-app-x/uts/buildin-object-api/promise.html) <https://issues.dcloud.net.cn/pages/issues/detail?id=3914>
* 修复 swiper-item个数动态减少后渲染和交互异常的Bug [详情](https://ask.dcloud.net.cn/question/175252)
* 修复 4.25版本引发的 vue3项目 页面组件setup情况下子组件无法通过$root.$scope获取getAppWebview的Bug [详情](https://ask.dcloud.net.cn/question/199111)
* 修复 部分情况下非对象字面量as为UTSJSONObject时会对这个变量创建一个新的UTSJSONObject实例 [详情](https://issues.dcloud.net.cn/pages/issues/detail?id=9059)
* 修复 非根目录 config.json 资源文件打包后不存在 [详情](https://issues.dcloud.net.cn/pages/issues/detail?id=8989)
* 修复 4.19版本引发的 uts加密插件包含easycom组件时，云打包报错 [详情](https://issues.dcloud.net.cn/pages/issues/detail?id=12775)
* 修复 iOS uts组件 props 数组参数 没有作用 [详情](https://issues.dcloud.net.cn/pages/issues/detail?id=8582)
* 修复 音频播放 AudioPlayer 在 iOS16 及以下系统断开耳机时声音暂停了但没有回调 onPause 事件的Bug
* 修复 视频选择开启压缩后在iphone16设备上无法触发回调的Bug [详情](https://ask.dcloud.net.cn/question/199797)

[历史版本，提取码: 4xke](https://pan.baidu.com/s/1f78pNLsbxEiiSS1quIbaNg?pwd=4xke)

[历次更新日志](update_history_iOS_release.md)


## iOS 离线SDK - Alpha版

### 2024年12月18日发布——HBuilderX（4.42.2024121808-alpha）

[和彩云，提取码: 9M44](https://caiyun.139.com/m/i?115CoV6xxMpKi)

[百度网盘，提取码: 7bna](https://pan.baidu.com/s/19rcg8XyDx4hFINKwazaEGQ?pwd=7bna)

无

[历史版本，提取码: wccy](https://pan.baidu.com/s/1YEyKUMYx9v0anvPTxLdqZw?pwd=wccy)

[历次更新说明](update_history_iOS_alpha.md)
