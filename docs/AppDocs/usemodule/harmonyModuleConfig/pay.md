## Payment

### 支付宝支付

#### 配置依赖

支付宝支付依赖此ohpm包：`@uni_modules/uni-payment-alipay@1.0.1`。

在`oh-package.json5`文件内`dependencies`字段下添加如下内容：

```json
"@uni_modules/uni-payment-alipay": "1.0.1"
```

#### 注册模块

在uni_modules入口文件`index.generated.ets`内注册支付宝支付provider。

```typescript
import { registerUniProvider, uni } from "@dcloudio/uni-app-runtime";
import { UniPaymentAlipayProviderImpl } from "@uni_modules/uni-payment-alipay";

export function initUniModules() {
  initUniExtApi();
}

function initUniExtApi() {
  registerUniProvider("payment", "alipay", new UniPaymentAlipayProviderImpl());
}
```


