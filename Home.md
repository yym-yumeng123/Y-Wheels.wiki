### 准备工作

**准备把写的组件总结起来如何写的**


#### css 使用 scss

1. 使用淘宝镜像

`macOS` 系统直接运行下面的命令即可：
```
SASS_BINARY_SITE=https://npm.taobao.org/mirrors/node-sass/ npm install node-sass
```

2. 我们一般更希望能跨平台、并且直接使用 `npm install `安装所有依赖，所以我的做法是在项目内添加一个 `.npmrc `文件：
```
sass_binary_site=https://npm.taobao.org/mirrors/node-sass/
phantomjs_cdnurl=https://npm.taobao.org/mirrors/phantomjs/
electron_mirror=https://npm.taobao.org/mirrors/electron/
registry=https://registry.npm.taobao.org
```
这样使用 `npm install` 安装 `node-sass、electron `和` phantomjs` 时都能自动从淘宝源上下载，但是在使用 `npm publish` 的时候要把 `registry `这一行给注释掉，否则就会发布到淘宝源上去了

