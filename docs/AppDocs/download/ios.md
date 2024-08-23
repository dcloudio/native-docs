## SDK 升级说明
如果您当前集成的 SDK 版本低于 HBuilderX 版本，但是功能都正常的话可以选择不升级 SDK，按照这个 [文档](https://ask.dcloud.net.cn/article/35627) 添加配置可以屏蔽版本不一致的弹窗提示，框架正常情况都是向下兼容的，您也可以查看一下更新日志考虑是否升级 SDK； 如果要升级可以更新离线sdk包下Bundles、inc、Libs目录下的文件。

## 注意事项
**功能模块中的依赖库需要依赖基础模块的库，更新SDK版本时，需要将使用到的基础库和功能模块的依赖库及资源文件统一升级，如果仅升级部分库可能会导致版本不一致出现问题；建议做法，将 SDK 整个放到工程路径下，添加依赖库或文件的时候通过 `选择本地文件的方式`添加，下次升级的时候直接整个覆盖SDK目录即可，避免每次都需要单独去挑选所依赖的库；**

**SDK目录下的 /SDK/Bundles/PandoraApi.bundle/feature.plist，如果之前有修改过需要开发者自行备份,升级完SDK再次覆盖此文件,避免升级造成部分功能异常**

**离线SDK更新后编译报错，可根据报错信息查看离线相关模块依赖库是否有更新**

**若使用百度网盘下载后解压失败，请使用和彩云下载**


## iOS 离线SDK - 正式版

### 2024年07月22日发布——HBuilderX（4.24.2024072208）

[和彩云，提取码: 0eDA](https://caiyun.139.com/m/i?115Cenj3eqskd)

[百度网盘，提取码: 3ac9](https://pan.baidu.com/s/1YKAH9dgKFx-5SstAUx-Q1g?pwd=3ac9)

+ 修复 uni.chooseLocation 页面获取当前位置报错的Bug[详情](https://ask.dcloud.net.cn/question/195066)

[历史版本，提取码: rqhr](https://pan.baidu.com/s/1CvmDywodH7y48dI_KIhmVA?pwd=rqhr)

[历次更新日志](update_history_iOS_release.md)


## iOS 离线SDK - Alpha版

### 2024年08月22日发布——HBuilderX（4.26.2024082213-alpha）

[和彩云，提取码: pdKW](https://caiyun.139.com/m/i?115Co9mnKx9B2)

[百度网盘，提取码: yc81](https://pan.baidu.com/s/1CQKDO1nJ2vt7527oUlW-jg?pwd=yc81)

+ 更新 云端打包环境 XCode 为 15.4 版、iOS SDK 为 17.5 版
+ 更新 uni-AD模块 穿山甲&Gromore SDK 为 6.4.0.1 版
+ 修复 nvue map 组件使用 google 地图时 circles 无法删除的Bug [详情](https://ask.dcloud.net.cn/question/195622)
+ 修复 nvue map 组件使用 v-if 指令设置为 false 时没有及时销毁原生地图实例的Bug
+ 修复 nvue web-view 组件在某些情况可能会显示 js 源码的Bug [详情](https://ask.dcloud.net.cn/question/194214)
+ 修复 音频播放 AudioPlayer 被其他三方中止播放时没有回调 pause 事件的Bug

[历史版本，提取码: xg57](https://pan.baidu.com/s/1B-HwCCKJ_TDw83UN04gHAw?pwd=xg57)

[历次更新说明](update_history_iOS_alpha.md)
