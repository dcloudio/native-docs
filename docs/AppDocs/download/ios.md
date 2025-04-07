## SDK 升级说明
如果您当前集成的 SDK 版本低于 HBuilderX 版本，但是功能都正常的话可以选择不升级 SDK，按照这个 [文档](https://ask.dcloud.net.cn/article/35627) 添加配置可以屏蔽版本不一致的弹窗提示，框架正常情况都是向下兼容的，您也可以查看一下更新日志考虑是否升级 SDK； 如果要升级可以更新离线sdk包下Bundles、inc、Libs目录下的文件。

## 注意事项
**功能模块中的依赖库需要依赖基础模块的库，更新SDK版本时，需要将使用到的基础库和功能模块的依赖库及资源文件统一升级，如果仅升级部分库可能会导致版本不一致出现问题；建议做法，将 SDK 整个放到工程路径下，添加依赖库或文件的时候通过 `选择本地文件的方式`添加，下次升级的时候直接整个覆盖SDK目录即可，避免每次都需要单独去挑选所依赖的库；**

**SDK目录下的 /SDK/Bundles/PandoraApi.bundle/feature.plist，如果之前有修改过需要开发者自行备份,升级完SDK再次覆盖此文件,避免升级造成部分功能异常**

**离线SDK更新后编译报错，可根据报错信息查看离线相关模块依赖库是否有更新**

**若使用百度网盘下载后解压失败，请使用和彩云下载**


## iOS 离线SDK - 正式版

### 2025年03月25日发布——HBuilderX（4.57.2025032507）

[和彩云，提取码: cd3s](https://caiyun.139.com/m/i?2m90cxTQEFm2m)

[百度网盘，提取码: 5fdf](https://pan.baidu.com/s/19jLdAB_Uh8IQ9a3OM3AsIg?pwd=5fdf)

无

[历史版本，提取码: ax9u](https://pan.baidu.com/s/1TqY4qqbi6xhKenOVECRbkw?pwd=ax9u)

[历次更新日志](update_history_iOS_release.md)


## iOS 离线SDK - Alpha版

### 2025年04月03日发布——HBuilderX（4.61.2025040322-alpha）

[和彩云，提取码: pzol](https://caiyun.139.com/m/i?2mknYVELn41fh)

[百度网盘，提取码: 8qxy](https://pan.baidu.com/s/1kCaG7L7u4LRoUDE7b1pTkg?pwd=8qxy)

* 修复 Canvas 设置不支持字体小数、 font-weight 不支持更多自重和数字的Bug [详情](https://github.com/dcloudio/uni-app/issues/5329)
* 修复 textarea 组件在某些情况下，在APP端 iOS 模拟器中无法渲染的Bug [详情](https://ask.dcloud.net.cn/question/206746)
* 修复 在有拦截器的情况下，切换 tabbar 时索引与页面不对应的Bug [详情](https://ask.dcloud.net.cn/question/147649)
* 新增 uni-AD模块 支持 泛连、华夏乐游 渠道

[历史版本，提取码: 1tjd](https://pan.baidu.com/s/1ohysmtW5wt8Y5-sKDb1O1g?pwd=1tjd)

[历次更新说明](update_history_iOS_alpha.md)
