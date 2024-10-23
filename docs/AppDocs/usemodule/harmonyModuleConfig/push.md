## Push

### uni-push

#### 配置依赖

统一推送服务依赖此ohpm包：`@uni_modules/uni-push@1.0.1`。

在`oh-package.json5`文件内`dependencies`字段下添加如下内容：

```json
"@uni_modules/uni-push": "1.0.1"
```

### 注册模块

在uni_modules入口文件`index.generated.ets`内注册uni-push api。

```typescript
import { registerUniProvider, uni } from "@dcloudio/uni-app-runtime";
import { getPushClientId,onPushMessage,offPushMessage,createPushMessage,setAppBadgeNumber } from '@uni_modules/uni-push'

export function initUniModules() {
  initUniExtApi();
}

function initUniExtApi() {
  uni.getPushClientId = getPushClientId
  uni.onPushMessage = onPushMessage
  uni.offPushMessage = offPushMessage
  uni.createPushMessage = createPushMessage
  uni.setAppBadgeNumber = setAppBadgeNumber
}
```