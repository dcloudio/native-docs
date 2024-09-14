> 此文档适用于 HBuilderX 4.28（待发布）、uni-app cli 4.28 及之后的版本，4.27 及之前的版本请参考：[鸿蒙离线集成](./harmony-v1.md)

## 集成编译产物到项目内

如下文档使用`/resource`指代鸿蒙资源输出目录

1. 将 uni_modules 入口文件移动到`/entry/src/main/ets/uni_modules/index.generated.ets`, 如果目录不存在则需要手动创建

移动`/resource/uni_modules_packages/index.generated.ets`文件到鸿蒙项目`/entry/src/main/ets/uni_modules/index.generated.ets`

![](https://web-ext-storage.dcloud.net.cn/uni-app/harmony/dev/20240904152004.jpg)

2. 将 uni_modules 文件部署到鸿蒙工程内

移动`/resource/uni_modules_packages`目录下的模块目录到鸿蒙项目`/uni_modules`目录

![](https://web-ext-storage.dcloud.net.cn/uni-app/harmony/dev/20240914143945.jpg)

编译到鸿蒙时每个 uts api 的 uni_module 都会创建一个鸿蒙的静态库。对于静态库有两个概念需要区分一下。

- 静态库的 module 名称（如下称为 moduleName），每个静态库的名称，只允许大小写字母加下划线组成
- 静态库的包名（如下称为 packageName），静态库被 import 时的名称，类似 npm 包名

对于一个名称为 uni-getBatteryInfo 的 uni_module，它的 moduleName 为`uni_modules__uni_getBatteryInfo`，packageName 为`@uni_modules/uni-getBatteryInfo`。

packageName 规则较为简单，给 uni_module 名称前加上`@uni_modules`前缀即可

moduleName 是在 packageName 的基础上生成的，移除@符号，将/替换为两个下划线，将-替换为一个下划线

3. 修改鸿蒙项目`oh-package.json5`

为所有本地 uts api 的 uni_module 及其他三方依赖注册 packageName。uni-app 编译器会自动在`/resource/uni_modules_packages`目录下生成`oh-package.json5`文件，该文件包含了所有依赖的信息，可以直接将此文件合并到鸿蒙项目的`oh-package.json5`文件内。

以 uni-getBatteryInfo 为例，在`oh-package.json5`文件内`dependencies`字段下添加如下内容

```json
"@uni_modules/uni-getBatteryInfo": "./uni_modules/uni-getBatteryInfo"
```

4. 修改鸿蒙项目`build-profile.json5`

为所有本地 uts api 的 uni_module 注册 moduleName。uni-app 编译器会自动在`/resource/uni_modules_packages`目录下生成`build-profile.json5`文件，该文件包含了所有模块的信息，可以直接将此文件合并到鸿蒙项目的`build-profile.json5`文件内。

以 uni-getBatteryInfo 为例，在`build-profile.json5`文件内`modules`数组内添加如下内容

```json
{
  "name": "uni_modules__uni_getBatteryInfo",
  "srcPath": "./uni_modules/uni-getBatteryInfo"
}
```

5. 将生成资源内的`/resource/manifest.json`的 distribute 节点移动到鸿蒙项目`/entry/src/main/ets/entryability/distribute.json`内。与鸿蒙无关的信息可自行移除

![](https://web-ext-storage.dcloud.net.cn/uni-app/harmony/dev/20240914143236.jpg)

6. 将小程序打包出的资源（cli 项目使用 npm run build:app-harmony 生成）拷贝到`/entry/src/main/resources/resfile/apps/HBuilder`目录（**注意是 resfile 不是 rawfile**）。

![](https://web-ext-storage.dcloud.net.cn/uni-app/harmony/dev/20240914143649.jpg)
