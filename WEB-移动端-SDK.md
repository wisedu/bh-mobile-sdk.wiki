根据讨论以后移动端的 App 会采取 H5 的形式开发，以适应应用跑在多端的需求。为了实现这一目标，需要有一套统一的 SDK 封装出微信和今日校园能力，支持两端的开发。

SDK 的封装基于移动团队的 cordova 的封装和[微信 jssdk](http://mp.weixin.qq.com/wiki/7/aaa137b55fb2e0456bf8dd9148dd613f.html)

因为微信 SDK 并没有提供太多的native 能力，一次在产品设计的时候微信的功能不应设计的复杂，一些复杂的交互或者功能微信并不能完全实现，具体能不能实现需要根据 SDK 的封装来决定，如果在 H5 应用中使用了微信不支持的SDK，接口会发出警告。

本文档只是对 sdk 的描述并不是具体的接口文档

## SDK 详情

### 安装

1. 提供两种方式引入方式, script , commonjs module loader
2. 提供 npm 包供下载，便于通过 semver version 管理 sdk 的发布
3. 必须调用 sdk 的 init 的方法才可获得 sdk 能力

```javascript
import SDK from 'bh-mobile-sdk'

SDK.init(() => {
  // 只有在这才能开始获得 Hybrid 的能力
})
```

## 使用

## 公有 API

### OSS 相关

封装 阿里云 OSS 相关操作

