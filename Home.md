# 微信小程序 for IMWeb

## 前言
无规矩不成方圆<br>
这是针对微信小程序项目的开发规范<br>
也是 [IMWeb Team](https://imweb.github.io/) 目前所遵循的开发规范<br>

这里假定你已经是一位具备前端开发经验的从业人员<br>
如果你们团队在小程序领域是零经验，零基础<br>
那么你可以按照下面的开发之路从零搭建你的小程序项目！

在开始之前，建议你可以先看下我们的[原则](https://github.com/imweb/imweb-wxapp/wiki/principle)

## 开发之路
首先你要创建一个文件夹，名字随便你喜欢，一般是我们的项目名字<br>
so，请看我们的第一份规范：[项目名称规范](https://github.com/imweb/imweb-wxapp/wiki/proj_name)
> 当然，是先创建项目来 `git init` 或者先创建 `git` 项目 `clone` 下来就随个人喜欢了

到了我们的文件夹里面了，注意我希望是空文件夹<br>
这时，我们可以通过脚手架工具创建我们的项目：
``` bash
npm i -g yo generator-imweb-wxapp
yo imweb-wxapp:app
```

创建完骨架之后，可以看下我们都生成了什么文件？详情可参考：[项目结构规范](https://github.com/imweb/imweb-wxapp/wiki/proj_structure)

在码代码之前，我们首先要做一件事情，就是把依赖先安装一下
``` bash
npm run init
```

好，现在你就可以愉快的码代码啦！
如何创建页面和组件？请参考[微信小程序官方文档](https://developers.weixin.qq.com/miniprogram/dev/devtools/edit.html#%E6%96%87%E4%BB%B6%E6%94%AF%E6%8C%81)
> 我们认为小程序开发工具的文件生成功能已经足够满足需求，所以没有提供相应的脚手架

**注意：** 如果你更加喜欢在 `vscode` 中开发，并且希望使用 `postcss` 功能的话，请看下刚刚创建出来的小程序项目的根目录的 `README.md`
文件，它会告诉你怎么做！

## 重要备忘
* 目前设置的最低基础库版本是：`2.2.5`，这个需要与时俱进的

## 导航
* [原则](https://github.com/imweb/imweb-wxapp/wiki/principle)
* [项目名称规范](https://github.com/imweb/imweb-wxapp/wiki/proj_name)
* [项目结构规范](https://github.com/imweb/imweb-wxapp/wiki/proj_structure)
* [项目基础能力](https://github.com/imweb/imweb-wxapp/wiki/base_function)
* [基础工具库【内部】](https://github.com/imweb/imweb-wxapp/wiki/base_utils)
* [基础组件库【内部】](https://github.com/imweb/imweb-wxapp/wiki/base_components)
* [经验沉淀](https://github.com/imweb/imweb-wxapp/issues)
