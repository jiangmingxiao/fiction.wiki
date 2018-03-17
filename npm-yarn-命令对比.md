NPM YARN命令对比
-

* 初始化项目
```js
npm  init
yarn init
```
* 从 package.json 安装依赖
```js
npm install
yarn
```
* 安装指定包到依赖或者开发依赖
```js
npm install --save [package]
yarn add [package]

npm install --save-dev [package]
yarn add [package] [--dev/-D]
```
* 安装包到全局
```js
npm install --global [package]
yarn global add [package]
```
* 安装指定版本的包
```js
npm install [package]@[version]
yarn add [package]@[version]
```
* 重新下载所有包
```js
npm reubild
yarn install --force
```
* 卸载包
```js
npm uninstall [package]

npm uninstall --save [package]
yarn remove [package]

npm uninstall --save-dev [package]
```
* 升级包
```js
rm -rf node_modules && npm install
yarn upgrade
```
