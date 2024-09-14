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

### 2024年09月13日发布——HBuilderX（4.27.2024091308-alpha）

[和彩云，提取码: s6mD](https://caiyun.139.com/m/i?115CnoLhjqWug)

[百度网盘，提取码: izgx](https://pan.baidu.com/s/1Pd85wZBtT-Ks2u4W9X1HpQ?pwd=izgx)

+ 修复 音频播放 AudioPlayer 在弱网环境下触发 onWaiting 后可能不触发 onPlay 的Bug

[历史版本，提取码: k3uk](https://pan.baidu.com/s/1GMhCuLoxRnfOJIyiWap0wQ?pwd=k3uk)

[历次更新说明](update_history_iOS_alpha.md)
