## 模块/三方SDK配置介绍
1、配置离线打包工程时，可以根据需要进行 模块/三方SDK 的增删，这个过程需要对工程做出修改。

2、目前插件需要修改的项目包含Library、Framework、资源文件、info.plist、宏定义、LinkerFlags文件几项。

3、并不是所有的模块/三方SDK都要修改以上几项，大部分模块/三方SDK只需要修改其中几项即可。

4、如果app中出现“缺失功能提醒框”，需要按照下面步骤配置相应的模块/三方SDK即可。

![](https://img.cdn.aliyun.dcloud.net.cn/nativedocs/5SDKiOS/common/50289.png)

<!--
### 每个模块/三方SDK需要修改哪些项目，每个项目需要配置的值是什么，可以查看SDK中的Feature-iOS.xls文件。
![](https://img.cdn.aliyun.dcloud.net.cn/nativedocs/5SDKiOS/common/50292.png)
### 功能模块与 API 对应关系
-->


## 具体修改方法：

### 如何配置Library
    library为模块/三方SDK对应的库文件和依赖库，按照下图找到配置位置，点击“+”可以添加，选中.a库点击“-”可以删除
  ![](https://img.cdn.aliyun.dcloud.net.cn/nativedocs/5SDKiOS/common/1156s.png)
	
### 如何配置framework
    framework为模块/三方SDK依赖的库，按照下图找到配置位置，点击”+“可以添加，选中framework点击“-”可以删除
 ![](https://img.cdn.aliyun.dcloud.net.cn/nativedocs/5SDKiOS/common/1156s.png)

### 如何添加删除文件
    当需要使用的资源如图片、国际化文件等， 点击File->addFile 在弹出的对话框中选择响应文件即可，删除时在工程中选中该项目，点击delete键
![](https://img.cdn.aliyun.dcloud.net.cn/nativedocs/5SDKiOS/common/1155.png)

### 如何修改宏定义
    按照下图找到Macors，在弹出的窗口中点击“+”可以添加添加“-”可以删除
![](https://img.cdn.aliyun.dcloud.net.cn/nativedocs/5SDKiOS/common/1156.png)

### 如何修改LinkerFlags配置
    按照下图找到Other Linker Flags 点击该项，在弹出的窗口中点击"+"可以添加flag 点击"-"可以删除flag
   ![](https://img.cdn.aliyun.dcloud.net.cn/nativedocs/5SDKiOS/common/1154.png)
   ![](https://img.cdn.aliyun.dcloud.net.cn/nativedocs/5SDKiOS/common/1218.png)

### 如何开启日志打印
工程中引入`liblibLog.a`库和在`control.xml`里配置`debug="true"` 可以在集成的Xcode里输出`console.log()`日志。

### 如何添加SDK依赖库文件
SDK/Resources/Libs目录下找到需要的库文件，然后把找到需要的库拷贝到工程的libs目录下，再根据配置要求把相关的库引入到工程中，如下图：

![](https://img.cdn.aliyun.dcloud.net.cn/nativedocs/5SDKiOS/ModuleReference/nzkx2.png)
![](https://img.cdn.aliyun.dcloud.net.cn/nativedocs/5SDKiOS/ModuleReference/nzkx3.png)

<h3 id="moduletable"></h3>
  
  
## 基础及非三方模块依赖配置

### 基础模块

| SDK中的依赖库 | 系统依赖库 | 资源文件 |
|--------|--------|----------|
|libcoreSupport.a<br>liblibPDRCore.a<br>liblibUI.a<br>liblibNavigator.a<br>liblibNativeUI.a<br>liblibNativeObj.a<br>liblibAdSupport.a(IDFA)<br>liblibWeex.a<br>liblibPGInvocation.a<br>KSCrash.framework|CoreText.framework<br>JavaScriptCore.framework<br>WebKit.framework<br>CoreTelephony.framework<br>MobileCoreServices.framework<br>SystemConfiguration.framework<br>MediaPlayer.framework<br>AudioToolbox.framework<br>QuartzCore.framework<br>CFNetwork.framework<br>Foundation.framework<br>CoreFoundation.framework<br>CoreGraphics.framework<br>UIKit.framework<br>libc++.tbd<br>AVFoundation.framework<br>AssetsLibrary.framework<br>AddressBook.framework<br>CoreLocation.framework<br>QuickLook.framework<br>UserNotifications.framework|     PandoraApi.bundle<br>__uniappes6.js<br>uni-jsframework-dev.js<br>uni-jsframework.js<br>uni-jsframework-vue3.js<br>uni-jsframework-vue3-dev.js<br>weexUniJs.js<br>weex-polyfill.js<br>unincomponents.ttf  |

### Accelerometer(加速度传感器)

| SDK中的依赖库 | 系统依赖库 |
|--------|--------|
| liblibAccelerometer.a | Accelerate.framework |

### Audio(音频)

| SDK中的依赖库 | 系统依赖库 | 权限描述 |
|--------|--------|----------|
| liblibMedia.a<br>libopencore-amrnb.a<br>libmp3lame.a<br>DCUniRecord.framework | AVFoundation.framework | NSMicrophoneUsageDescription |

### Camera(摄像头)/Gallery(图片选择)
| SDK中的依赖库 | 系统依赖库 | 资源文件 | 权限描述 |
|--------|--------|----------|----------|
| liblibCamera.a |AssetsLibrary.framework<br>Accelerate.framework<br>Photos.framework<br>CoreMedia.framework<br>MetalKit.framework<br>GLKit.framework| DCTZImagePickerController.bundle<br>DCMediaEditingController.bundle |NSCameraUsageDescription<br>NSPhotoLibraryUsageDescription<br>NSPhotoLibraryAddUsageDescription<br>NSMicrophoneUsageDescription |

### Contacts(通讯录)
| SDK中的依赖库 | 系统依赖库 | 权限描述 |
|--------|--------|----------|
| liblibContacts.a | AddressBookUI.framework<br>AddressBook.framework<br>AVFoundation.framework<br>CoreVideo.framework<br>CoreMedia.framework | NSContactsUsageDescription |

### File(文件系统)
| SDK中的依赖库 |
|--------|
| liblibIO.a | 

### Messaging(短彩邮件消息)
| SDK中的依赖库 | 系统依赖库 |
|--------|--------|
| liblibMessage.a | MessageUI.framework |

### Orientation(设备方向)
| SDK中的依赖库 | 系统依赖库 |
|--------|--------|
| 	liblibOrientation.a | CoreLocation.framework |

### Proximity(距离传感器)
| SDK中的依赖库 |
|--------|
| liblibPGProximity.a| 

### XMLHttpRequest(网络请求)
| SDK中的依赖库 |
|--------|
| liblibXHR.a| 

### Zip
| SDK中的依赖库 |
|--------|
| liblibZip.a| 

### Barcode
| SDK中的依赖库 | 系统依赖库 | 权限描述 |
|--------|--------|----------|
|liblibBarcode.a<br>libDCUniBarcode.a<br>libDCUniZXing.a<br>libuchardet.a|AVFoundation.framework<br>ImageIO.framework<br>CoreVideo.framework<br>CoreMedia.framework<br>libiconv.2.tbd|NSCameraUsageDescription|

### Video(视频播放)
| SDK中的依赖库 | 系统依赖库 | 资源文件 |
|--------|--------|----------|
|libDCUniVideo.a<br>liblibVideo.a<br>DCUniVideoPublic.framework<br>IJKMediaFrameworkWithSSL.framework<br>Masonry.framework|libc++.tbd<br>libbz2.tbd<br>libz.tbd<br>AudioToolbox.framework<br>AVFoundation.framework<br>CoreGraphics.framework<br>CoreMedia.framework<br>CoreVideo.framework<br>VideoToolbox.framework<br>MediaPlayer.framework<br>MobileCoreServices.framework<br>OpenGLES.framework<br>QuartzCore.framework<br>UIKit.framework<br>VideoToolbox.framework|DCSVProgressHUD.bundle<br>DCPGVideo.bundle|

### Fingerprint(指纹识别)
| SDK中的依赖库 | 系统依赖库 |
|--------|--------|
| 	liblibFingerprint.a | LocalAuthentication.framework |

### FaceId(人脸识别)
| SDK中的依赖库 | 系统依赖库 | 权限描述 |
|--------|--------|----------|
| 	libDCUniFaceId.a | LocalAuthentication.framework |NSFaceIDUsageDescription|

### BlueTooth(蓝牙)
| SDK中的依赖库 | 系统依赖库 | 权限描述 |
|--------|--------|----------|
| 	liblibBlueTooth.a | CoreBluetooth.framework |NSBluetoothPeripheralUsageDescription<br>NSBluetoothAlwaysUsageDescription|

### Sqlite(数据库)
| SDK中的依赖库 | 系统依赖库 |
|--------|--------|
|liblibSqlite.a| libsqlite3.0.tbd |

### iBeacon
| SDK中的依赖库 | 系统依赖库 | 权限描述 |
|--------|--------|----------|
| 	liblibBeacon.a | CoreBluetooth.framework<br>CoreLocation.framework |NSBluetoothPeripheralUsageDescription<br>NSBluetoothAlwaysUsageDescription|



### 其他三方模块SDK配置

* [定位配置](/AppDocs/usemodule/iOSModuleConfig/geolocation.md)
* [推送配置](/AppDocs/usemodule/iOSModuleConfig/push.md)
* [分享配置](/AppDocs/usemodule/iOSModuleConfig/share.md)
* [登录鉴权配置](/AppDocs/usemodule/iOSModuleConfig/oauth.md)
* [地图配置](/AppDocs/usemodule/iOSModuleConfig/map.md)
* [支付配置](/AppDocs/usemodule/iOSModuleConfig/pay.md)
* [语音识别配置](/AppDocs/usemodule/iOSModuleConfig/speech.md)
* [直播推流配置](/AppDocs/usemodule/iOSModuleConfig/livepusher.md)
* [统计配置](/AppDocs/usemodule/iOSModuleConfig/statistic.md)
* [uni-AD广告联盟配置](/AppDocs/usemodule/iOSModuleConfig/uniad.md)
* [实人认证配置](/AppDocs/usemodule/iOSModuleConfig/facialRecognitionVerify.md)
* [iOS UIWebview配置](/AppDocs/usemodule/iOSModuleConfig/uiwebview.md)
