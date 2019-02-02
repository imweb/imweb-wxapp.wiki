# 基础组件库【内部】
UI 组件相关的公共库
> 基础组件库暂时 for IMWeb Team 内部，未来会开源出来

## 概况
* 每个组件一个 `npm` 包，名称规则为：`@tencent/weapp-${组件名字}`
* 在腾讯内部 npm 仓库中可以搜到

## 构建
使用微信小程序官方提供的[命令行工具](https://github.com/wechat-miniprogram/miniprogram-cli)搭建<br>
技术栈为：`gulp` + `webpack`
> 在官方命令行工具生成的项目框架的基础上进行修改，使其支持多个包的能力<br>
> 目前官方暂不支持同时管理多个组件的模式，因此只能自己开发了

## 组件列表
### weapp-canvas-poster
画海报组件

### weapp-cos
`cos` 文件上传组件

### weapp-nohost
`nohost` 组件






