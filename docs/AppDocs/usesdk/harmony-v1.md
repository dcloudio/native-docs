> 此文档适用于 HBuilderX 4.27、uni-app cli 4.27 及之前的版本，4.28 及之后的版本请参考：[鸿蒙离线集成](./harmony.md)

## 配置鸿蒙原生项目

### HBuilderX 4.26 及 uni-app cli 4.26 之前的版本

1. 下载 uni-app 鸿蒙离线 SDK template-1.3.7.tgz [下载地址](https://web-ext-storage.dcloud.net.cn/uni-app/harmony/zip/template-1.3.7.tgz)

2. 解压刚下载的压缩包，将解压后的模板工程在 DevEco-Studio 中打开

3. 在 uni-app 项目 manifest.json 文件中配置上面解压的鸿蒙工程路径

编辑 manifest.json 文件，新增如下配置：

```json
"app-harmony": {
  "projectPath": "上一步下载的template-1.3.7.tgz的解压地址/package"
}
```

### HBuilderX 4.27 版本

直接使用 HBuilderX 发行菜单的`App-harmony本地打包`即可得到完整的鸿蒙项目

### uni-app cli 4.27 版本

1. 下载 uni-app 鸿蒙离线 SDK template-1.3.7.tgz [下载地址](https://web-ext-storage.dcloud.net.cn/uni-app/harmony/zip/template-1.3.7.tgz)

2. 解压刚下载的压缩包，将解压后的模板工程在 DevEco-Studio 中打开

3. uni-app cli 4.27 版本会忽略 manifest.json 中的 app-harmony.projectPath 配置，需要手动将 uni-app 项目的编译产物导入到鸿蒙项目内
