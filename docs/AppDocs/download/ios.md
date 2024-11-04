## SDK 升级说明
如果您当前集成的 SDK 版本低于 HBuilderX 版本，但是功能都正常的话可以选择不升级 SDK，按照这个 [文档](https://ask.dcloud.net.cn/article/35627) 添加配置可以屏蔽版本不一致的弹窗提示，框架正常情况都是向下兼容的，您也可以查看一下更新日志考虑是否升级 SDK； 如果要升级可以更新离线sdk包下Bundles、inc、Libs目录下的文件。

## 注意事项
**功能模块中的依赖库需要依赖基础模块的库，更新SDK版本时，需要将使用到的基础库和功能模块的依赖库及资源文件统一升级，如果仅升级部分库可能会导致版本不一致出现问题；建议做法，将 SDK 整个放到工程路径下，添加依赖库或文件的时候通过 `选择本地文件的方式`添加，下次升级的时候直接整个覆盖SDK目录即可，避免每次都需要单独去挑选所依赖的库；**

**SDK目录下的 /SDK/Bundles/PandoraApi.bundle/feature.plist，如果之前有修改过需要开发者自行备份,升级完SDK再次覆盖此文件,避免升级造成部分功能异常**

**离线SDK更新后编译报错，可根据报错信息查看离线相关模块依赖库是否有更新**

**若使用百度网盘下载后解压失败，请使用和彩云下载**


## iOS 离线SDK - 正式版

### 2024年09月30日发布——HBuilderX（4.29.2024093009）

[和彩云，提取码: k3P1](https://caiyun.139.com/m/i?115CoQwTWeIuJ)

[百度网盘，提取码: uasq](https://pan.baidu.com/s/1Esh_OnB3ImqxLBKpCiQSLw?pwd=uasq)

+ 修复 iPhone 16 设备无法获取手机型号的Bug
+ 修复 iOS 18 系统调用拨打电话等API失败的Bug [详情](https://ask.dcloud.net.cn/question/198814)

[历史版本，提取码: kv38](https://pan.baidu.com/s/1DkpvOxd5iq3zGbaiQiIKhA?pwd=kv38)

[历次更新日志](update_history_iOS_release.md)


## iOS 离线SDK - Alpha版

### 2024年11月01日发布——HBuilderX（4.32.2024110103-alpha）

[和彩云，提取码: tLos](https://caiyun.139.com/m/i?115CnRW2CrmgN)

[百度网盘，提取码: ku1w](https://pan.baidu.com/s/11i6DcmsrezpQnbr8p886Sg?pwd=ku1w)

* 修复 4.31版本引发的 rpx 渲染异常的Bug [详情](https://issues.dcloud.net.cn/pages/issues/detail?id=11253)
* 修复 4.31版本引发的 vue 和 nvue 页面混合项目路由跳转异常问题 [详情](https://ask.dcloud.net.cn/question/200528)

[历史版本，提取码: zjzs](https://pan.baidu.com/s/1MlCmUmfhcGvt3lC8EITaoQ?pwd=zjzs)

[历次更新说明](update_history_iOS_alpha.md)
