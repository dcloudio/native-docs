> 此文档适用于 HBuilderX 4.27、uni-app cli 4.27 及之前的版本，4.28 及之后的版本请参考：[导入资源到鸿蒙项目](./harmony.md)

## 集成编译产物到项目内

### HBuilderX 4.26 及 uni-app cli 4.26 之前的版本

不涉及自行部署 uni-app 编译产物到鸿蒙项目内，uni-app 项目 manifest.json 文件中配置鸿蒙工程路径后会自动输出到鸿蒙项目内。

### HBuilderX 4.27 版本

直接使用 HBuilderX 发行菜单的`App-harmony本地打包`即可得到完整的鸿蒙项目

### uni-app cli 4.27 版本

1. 将小程序打包出的资源拷贝到`/entry/src/main/resources/rawfile/apps/HBuilder`目录

![](https://web-ext-storage.dcloud.net.cn/uni-app/harmony/dev/20240914165752.png)

2. 将生成资源 uni_modules 内的 uts api 模块及入口文件`index.generated.ets`拷贝到`/entry/src/main/ets/uni_modules/index.generated.ets`目录。如未使用 uts api 的 uni_module 则无需拷贝。
