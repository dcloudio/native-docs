## 开发环境

- DevEco-Studio 5.0.3.400 以上 [下载地址](https://developer.huawei.com/consumer/cn/download/)
- 鸿蒙系统版本 API 12 以上 （DevEco-Studio有内置鸿蒙模拟器）
- HBuilderX-4.24+ [下载地址](https://www.dcloud.io/hbuilderx.html)
- 下载uni小程序 SDK [详情](/UniMPDocs/SDKDownload/harmony.md)

## 配置uni小程序SDK@mpsdk

1. 修改鸿蒙项目根目录文件 `oh-package.json5` 的依赖 `"@dcloudio/uni-app-runtime": "版本号"`，如下图所示 [查看最新版本号](../SDKDownload/harmony.md#SDK下载)

![](https://web-ext-storage.dcloud.net.cn/uni-app/harmony/dev/6ed02769-bbf1-46a9-aae5-80cebc86ba82.png)

2. 点击右上角 Sync Now，并等待 Sync 结束

## 集成小程序应用资源到项目内

### 直接导入编译后的资源

将小程序打包出的资源（cli项目使用npm run build:app-harmony生成）拷贝到`entry/src/main/resources/resfile/apps/${小程序AppId}`目录。

![](https://web-ext-storage.dcloud.net.cn/uni-app/harmony/dev/1725101625314.jpg)

### 通过生成wgt包方式导入资源

选中您的 uni-app 项目，右键->发行->原生App-制作应用wgt包

![](https://web-ext-storage.dcloud.net.cn/uni-app/harmony/dev/61fe8c51-b09a-4d06-8198-801d40ea1bc1.png)

项目编译完成后会在控制台，输出wgt包的路径，点击路径可以直接打开wgt所在目录

![](https://web-ext-storage.dcloud.net.cn/uni-app/harmony/dev/272ef648-80dd-477e-8530-256c5773784a.png)

![](https://ask.dcloud.net.cn/uploads/article/20200225/9e9da9a8e0a0a5da8c331917a0225ba5.png)

如图，`__UNI__6275E02.wgt` 就是应用资源包，（`__UNI__6275E02` 为小程序的 appid）

将生成的wgt包拷贝到 `entry/src/main/resources/resfile` 目录下，如下图所示

![](https://web-ext-storage.dcloud.net.cn/uni-app/harmony/dev/ff682a70-b6fe-4f2d-9fec-e34c53694315.png)

再通过 `releaseWgtToRunPath` 函数释放 wgt 包到运行目录，最后通过 `openUniMP` 函数打开小程序，代码如下

```ts
import { openUniMP,isExistsUniMP, releaseWgtToRunPath } from '@dcloudio/uni-app-runtime';

@Entry
@Component
struct Index {
  @State message: string = 'Hello World';

  build() {
    RelativeContainer() {
      Text(this.message)
        .id('HelloWorld')
        .fontSize(50)
        .fontWeight(FontWeight.Bold)
        .alignRules({
          center: { anchor: '__container__', align: VerticalAlign.Center },
          middle: { anchor: '__container__', align: HorizontalAlign.Center }
        })
        .onClick(async ()=>{
          const mpId = "__UNI__6275E02"

          await new Promise<void>((resolve, reject) => {
            try {
              // 判断应用是否已释放到运行目录
              let isExists = isExistsUniMP(mpId)
              console.log("isExists:"+isExists)
              // 拼接wgt包路径
              let path = getContext().resourceDir + "/"+mpId+".wgt"
              // 释放 wgt 包到运行目录
              releaseWgtToRunPath(mpId,path, (code:number, data: object)=>{
                console.log(JSON.stringify({code,data}))
                resolve()
              })
            } catch(err){
              reject(err)
            }
          })
          // 启动小程序
          const mp = openUniMP(mpId)
          mp.on('close',()=>{
             console.log('UniMP-close')
          })
          mp.on('show',()=>{
            console.log('UniMP-show')
          })
          mp.on('hide',()=>{
            console.log('UniMP-hide')
          })
        })
    }
    .height('100%')
    .width('100%')
  }
}
```

## 代码实现

### 初始化uniMPSDK

打开鸿蒙项目文件 `entry/src/main/ets/entryability`，增加初始化uni小程序sdk的逻辑

共2行代码，如下图所示

```js
import { init } from '@dcloudio/uni-app-runtime'
```

```js
init(this, windowStage)
```

![](https://web-ext-storage.dcloud.net.cn/uni-app/harmony/dev/56ea26b8-f8df-4e73-a78a-0cbc2f62c9da.png)

### 启动内置uni小程序

通过 openUniMP 启动小程序

注意：前提是已[集成小程序应用资源到项目内](#集成小程序应用资源到项目内)

**示例：**

```ts
// entry/src/main/ets/pages/Index.ets
import { openUniMP } from '@dcloudio/uni-app-runtime';

@Entry
@Component
struct Index {
  @State message: string = 'Open UniMP';

  build() {
    RelativeContainer() {
      Button(this.message)
        .alignRules({
          center: { anchor: '__container__', align: VerticalAlign.Center },
          middle: { anchor: '__container__', align: HorizontalAlign.Center }
        })
        .onClick(async () => {
          const mp = openUniMP(`${小程序AppId}`) // 替换成真实的appId，和上一步的目录对应
        })
    }
    .height('100%')
    .width('100%')
  }
}
```

### 启动uni小程序设置右上角菜单

openUniMP 可以设置相应arguments(启动参数)，如下所示，设置了右上角menuActionSheet

**示例：**

```ts
// entry/src/main/ets/pages/Index.ets
import { openUniMP } from '@dcloudio/uni-app-runtime';

@Entry
@Component
struct Index {
	@State message: string = 'Open UniMP';

	build() {
		RelativeContainer() {
			Button(this.message)
				.alignRules({
					center: { anchor: '__container__', align: VerticalAlign.Center },
					middle: { anchor: '__container__', align: HorizontalAlign.Center }
				})
				.onClick(async () => {
					// 替换成真实的appId，和上一步的目录对应
					const mp = openUniMP(`${小程序AppId}`, {
						capsuleMenuActionSheetItems: [
							{
								id: '1',
								title: 'title1'
							},
							{
								id: '2',
								title: 'title2'
							}
						]
					}) 
					
					mp.on('menuItemClick',(id: string)=>{
						console.log('UniMP-menuItemClick: ' + id)
					})
				})
		}
		.height('100%')
		.width('100%')
	}
}
```

### 小程序和宿主通讯

```ts
// 小程序监听宿主消息
uni.onNativeEventReceive((event, data) => {
  console.log(`小程序收到宿主消息，事件：${event}，消息：${JSON.stringify(data)}`);
})

// 小程序向宿主发送消息
uni.sendNativeEvent(
  event,
  data,
  (...args) => {
    console.log(`宿主处理完成并返回如下信息：${JSON.stringify(args)}`)
  }
)
```

```typescript
// const mp = openUniMP(...)
// 宿主监听小程序消息
mp.on('uniMPEvent', (event, data, notify) => {
  console.log(`宿主收到小程序消息，事件：${event}，消息：${JSON.stringify(data)}`);
  notify('宿主成功接收小程序消息')
})

// 宿主向小程序发送消息
mp.sendUniMPEvent(event, data)
```