> 此文档适用于 HBuilderX 4.28（待发布）、uni-app cli 4.28 及之后的版本，4.27 及之前的版本请参考：[鸿蒙离线集成](./harmony-v1.md)

## 配置鸿蒙原生项目

1. 创建一个空的鸿蒙项目

2. 修改鸿蒙项目根目录文件 `oh-package.json5` 的依赖 `"@dcloudio/uni-app-runtime": "版本号"`，如下图所示

![](https://web-ext-storage.dcloud.net.cn/uni-app/harmony/dev/6ed02769-bbf1-46a9-aae5-80cebc86ba82.png)

3. 点击右上角 Sync Now，并等待 Sync 结束

4. 打开鸿蒙项目文件 `/entry/src/main/ets/entryability/EntryAbility.ets`，增加 uni-app sdk 初始化逻辑。传入三方 sdk 配置。

```ts
import { UniEntryAbility, uni } from "@dcloudio/uni-app-runtime";
import { initUniModules } from "../uni_modules/index.generated";
import BuildProfile from "BuildProfile";

initUniModules();

export default class EntryAbility extends UniEntryAbility {
  constructor() {
    super("HBuilder", {
      debug: BuildProfile.DEBUG,
      getui: {
        // uni-push相关配置，如果没用到无需配置
        appid: "your appid",
      },
      qqmap: {
        // 腾讯地图相关配置，如果没用到无需配置
        key: "your key",
      },
    });
  }
}
```
