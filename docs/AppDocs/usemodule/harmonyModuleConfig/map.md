## 腾讯地图

### 模块依赖

目前在鸿蒙端uni-app内置腾讯地图模块（使用web端方案），因此无需配置模块依赖

### 配置腾讯地图key

在`entry/src/main/module.json5`文件内配置腾讯地图key。

```json
{
  "module": {
    // ...
    "metadata": [
      {
        "name": "TENCENT_MAP_KEY",
        "value": "腾讯地图的key"
      }
    ],
    // ...
  }
  // ...
}
```

**注意**

- 由于腾讯地图key在web端方案内使用，因此在申请腾讯地图key时需要将域名白名单留空以便地图能正确加载出来。