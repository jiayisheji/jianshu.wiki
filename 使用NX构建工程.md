> 说在前面，感谢2年来不断有人给我点赞，你们没有放弃我，我没有不能把它就这样埋没。重新开启。

话说这两年来，一直在工作中使用Angular，大大小小有10余个项目，不断总结项目经验，改进写法，让项目跟灵活，扩展性更高，更容易迁移。我也从一个小白慢慢成长。

其中是这个项目经历了，三个时期，也算是我成长见证：

1. 从最初的技术栈nodejs+express+mongodb+vue2+angular4+typescript，经历的typescript虐我千百遍，我待它如初恋。

2. 发现nestjs，原来可以像angular写nodejs，同一套技术栈，统一思想，同一个世界，同一个梦想。

3. 我发现2次改变，始终没有改变项目构建问题，这次迎来了新的东西，[NX](nx.dev)，这个说的简单是angular-cli的拓展工具，说的复杂点是一组针对[Monorepos](https://trunkbaseddevelopment.com/monorepos/)的可扩展开发工具。

那么接下来我们就要一步一步构建项目：

> 2年了，你知道我怎么过的吗，开发工具都升级了。

卸载你电脑里面`node.exe`，是的卸载。

使用[nvm for windows](https://github.com/coreybutler/nvm-windows)， （ios 不用我教了，跳过）

```bash
nvm install v12.13.0
```

npm安装失败

```text
Downloading node.js version 12.13.0 (64-bit)...
Complete
Creating D:\nvm\temp

Downloading npm version 6.12.0... Download failed. Rolling Back.
Rollback failed. remove D:\nvm\temp\npm-v6.12.0.zip: The process cannot access the file because it is being used by another process.
Could not download npm for node v12.13.0.
Please visit https://github.com/npm/cli/releases/tag/v6.12.0 to download npm.
It should be extracted to D:\nvm\v12.13.0
```

> **注意**：npm有时候会安装失败，那就只能复制`https://github.com/npm/cli/releases/tag/v6.12.0`，去手动下载

把它解压重命名为npm，丢到`D:\nvm\v12.13.0\node_modules`里面。

1. 如果你以前有安装过node，恭喜你中奖了，我这里的[兑奖包](https://pan.baidu.com/s/1kQwJx4WpgMz1Lti0Y9moNg)，口令：`9ofr`。里面有`npm`和`npm.cmd`
2. 如果你也用nvm有安装过其他版本，去其他版本里面拷贝`npm`和`npm.cmd`过来

拿到这2个文件丢到`D:\nvm\v12.13.0`里面即可

```bash
node -v
# v12.13.0
npm -v
# 6.12.0
```

环境也准备好了，开始干活了。

按照NX文档: 我们不装逼

直接[Getting Started](https://nx.dev/angular/getting-started/getting-started)

里面介绍3中安装方式，我们这里选择npm

```bash
npm init nx-workspace jianshu
```

就等着它安装，它可能需要安装一会，看你网速，我们可以休息一下。你也可以看看NX文档，好好了解一下。

然后就会出现有奖知识问答环节：

1. What to create in the new workspace (Use arrow keys)：
 - empty             [an empty workspace]
 - web components    [a workspace with a single app built using web components]
 - angular           [a workspace with a single Angular application]
 - angular-nest      [a workspace with a full stack application (Angular + Nest)]  选择
 - react             [a workspace with a single React application]
 - react-express     [a workspace with a full stack application (React + Express)]
 - next.js           [a workspace with a single Next.js application]

2. Application name：web (这里是第一次创建angular项目的名字，)

3. Default stylesheet format：
- CSS
- SASS(.scss)  [ http://sass-lang.com   ] 选择
- Stylus(.styl)[ http://stylus-lang.com ]
- LESS         [ http://lesscss.org     ]

Creating a sandbox with Nx...

Would you like to share anonymous usage data with the Angular Team at Google under
Google’s Privacy Policy at https://policies.google.com/privacy? For more details and
how to change this setting, see http://angular.io/analytics. (y/N)   问你要不要给你谷歌发送统计信息，我不允许

出现这样

```bash
new jianshu --preset="angular-nest" --appName="web" --style="scss" --collection=@nrwl/workspace
```

等待它安装依赖

安装完成：

1. Directory is already under version control. Skipping initialization of git.

会检查你的项目是否有git，如果有就会跳过，没有就会帮你`git init`

2.  Because you selected an Angular-specific preset, we generated an Nx workspace powered by the Angular CLI.

Run 'create-nx-workspace --help' to see how to select a different CLI.

这里没有全局安装Angular CLI，后面只能靠nx的命令行

3.  Nx CLI is not installed globally.

This means that you might have to use "yarn nx" or "npm nx" to execute commands in the workspace. Run "yarn global add @nrwl/cli" or "npm install -g @nrwl/cli" to be able to execute command directly.

我们不能直接使用`npm nx`，可以在`npm scripts`包一层，`npm run nx`，这个命令已经帮我们弄好了。

4. First time using Nx? Check out this interactive Nx tutorial.

https://nx.dev/angular/tutorial/01-create-application

提醒我们多看文档多看文档多看文档，重要事情说三遍。

现在构建的工程Angular版本是8.2.0，Nest版本是6.8.3。

NX里面有更多的工具选择，特别在测试套件里面，单元测试使用`Jest`，e2e测试使用`Cypress`。

使用`prettier`美化代码

还有一个比较重要是事实`tslint`要挂了，已经进入倒计时了，`angular9`目前还没有迁移打算，NX已经准备迁移`eslint`。

全部安装完成，我发现多了一个`jianshu`文件夹，这是因为我在`jianshu`这个git里面创建的nx工作区，把里面代码拷贝出来，删除jianshu文件夹即可。

初始化工作基本告一段落，接下来就是工程化必备准备。（ps：团队项目必备）

在团队里面最重要是代码风格统一，angular利用tslint给我们统一了ts文件，那html和css肿么办。

我们先来处理css，项目我们使用scss，使用[stylelint](https://stylelint.io/)，检查css风格

```bash
npm install -D stylelint stylelint-config-recommended-scss stylelint-config-standard stylelint-scss stylelint-config-prettier
```

根目录创建配置文件`.stylelintrc`这里不贴代码了，直接看项目配置。

再来处理html，使用[htmlhint](https://htmlhint.com)，检查html风格

```bash
npm install -D htmlhint
```

html相对来说就比较简单，只需要借助vscode插件即可，也安装工具

根目录创建配置文件`.stylelintrc`这里不贴代码了，直接看项目配置。html规则特别少只有23条，灵活的都比较低，为了保证代码统一还是推荐使用。

接下来是关于代码提交的（总有刁民想害朕）

选择大部分都是使用git管理代码，总有人不安规矩办事，需要约束他们。

无规矩不成方圆，先安装必要依赖

```bash
npm install -D husky lint-staged @commitlint/cli @commitlint/config-conventional commitizen standard-version
```

1. husky：是一个git钩子 一般常用就是这三个 配合起来可以做很多事情，
- pre-commit：提交之前
- pre-push：推送仓库之前
- commit-msg：提交填写消息

> 比如验证提交信息是否填写规范，和国际接轨，看看angular那漂亮的提交信息，是不是很羡慕，你也可以。还可以执行脚本，比如推送仓库之前跑测试脚本。
2. lint-staged：在提交之前检查风格问题，并自动修复，在pre-commit里面使用
3. commitlint：验证提交信息，在commit-msg里面使用
4. commitizen：像angular一样的逼格提交信息命令行交互
5. standard-version：根据commitizen的逼格信息，生成`CHANGELOG.md`文件

之前太年轻了，啥都不懂，2年来学了不少东西，这次就都用上。

> 关于`commitizen`有个vscode有个插件，`knisterpeter.vscode-commitizen`,注意`0.8.4`有bug，[传送门](https://github.com/KnisterPeter/vscode-commitizen/issues/222)，使用`0.8.3`就好了，等着`0.8.5`在升级。

配置husky:

package.json

```json
{
...
"husky": {
    "hooks": {
      "commit-msg": "commitlint -E HUSKY_GIT_PARAMS",
      "pre-commit": "lint-staged"
    }
},
...
}
```

配置lint-staged

package.json

```json
{
...
"lint-staged": {
    "{apps,libs}/**/*.{ts,json,md,scss,html}": [
      "yarn affected:lint  --uncommitted --parallel --fix",
      "yarn format:write --uncommitted",
      "git add"
    ]
},
...
}
```

配置commitlint

默认需要这样配置

package.json

```json
{
...
"commitlint": {
    "extends": [
      "@commitlint/config-conventional"
    ]
},
...
}
```

但是我们拒绝默认

在根目录创建一个`commitlint.config.js`文件

参照这个规则[文档](https://commitlint.js.org/#/reference-rules)即可

你就可以为所欲为。可以根据自己项目定制`scope-enum`。

我为我们这个项目创建：

```text
   /**
     * scope-enum 提交scope的枚举
     * docs： 文档 docs
     * libs： 库 libs
     * web: 前端页面 apps/web
     * app: 移动端app apps/app
     * admin: 管理后台 apps/admin
     * api: 后端接口 apps/api
     * tools： 工具 tools
     * scripts: 项目脚本 scripts
     */
    'scope-enum': [
      2,
      'always',
      ['docs', 'libs', 'web', 'api', 'admin', 'app', 'tools', 'scripts']
    ],
```

配置commitizen：

其实commitizen配置也是和commitlint配置相关，需要创建一个`.cz-config.js`文件

对于一些英文看着别扭：代码就不贴了，自己去看这个文件，里面都有注释，如果需要修改按照对应的模板修改[cz-config-EXAMPLE](https://github.com/leonardoanalista/cz-customizable/blob/master/cz-config-EXAMPLE.js)。

这就全部团队配置信息。

接下来说一下重点信息：

```json
...
"scrips": {
```json
{
  "ng": "ng", // angular-cli默认命令
  "start": "ng serve", // angular-cli默认命令
  "build": "ng build", // angular-cli默认命令
  "test": "ng test", // angular-cli默认命令
  "lint": "nx lint && ng lint", // angular-cli默认命令 增强
  "e2e": "ng e2e", // angular-cli默认命令
  "affected:apps": "nx affected:apps", // 打印 apps 文件下app
  "affected:libs": "nx affected:libs", // 打印 libs 文件下lib
  "affected:build": "nx affected:build", // 编译全部的apps和libs
  "affected:e2e": "nx affected:e2e", // e2e测试全部的apps和libs
  "affected:test": "nx affected:test", // 单元测试全部的apps和libs
  "affected:lint": "nx affected:lint", // 风格检查全部的apps和libs
  "affected:dep-graph": "nx affected:dep-graph", // 生成整个项目关系图
  "affected": "nx affected", // nx affected命令
  "format": "nx format:write", // 格式化文件
  "format:write": "nx format:write", // 格式化文件
  "format:check": "nx format:check", // 格式化检查错误
  "update": "ng update @nrwl/workspace", // 更新工作区依赖
  "update:check": "ng update", // 更新依赖
  "workspace-schematic": "nx workspace-schematic", // 工作空间示意图
  "dep-graph": "nx dep-graph", // 生成整个项目关系图
  "help": "nx help" // nx 帮助
}
...
```

> `lint`和`affected:lint`区别：两个都是一样的功能，就是执行顺序不一样，`lint`先检查`libs`，在`apps`，`affected:lint`刚好相反。推荐`affected:lint`，至少它会先打印，它将要执行什么。

需要注意一下，nx可以生成需要实体文件，但是只支持angular，如果需要支持nest，需要安装nest-cli才行

```bash
npm install -D @nestjs/cli
```

在根目录创建一个`nest-cli.json`文件

```json
{
  "language": "ts",
  "collection": "@nestjs/schematics",
  "sourceRoot": "apps/api/src"
}
```

然后就可以愉快使用nest-cli了，[文档](https://docs.nestjs.com/cli/overview)

> nest-cli，不断完善中，也融合的了angular-cli，做全栈开发的准备。

基本完成了，


接下来介绍一个vscode插件，也是nx出品`angular-console`,它会自动读取项目根目录`angular.json`文件，根据规则生成task给我们运行，其实nest项目也是被内置到`angular.json`一起管理的。

如果你不用`angular-console`，或者vscode命令行，你就需要用单独命令行工具：

```bash
npm run start api  // 启动api
npm run start web  // 启动web
```

> nx很贴心，代码都帮我们配置好了。但是angular项目启动以后，不能自动打开浏览器需要配置一下

```json
"web": {
   "serve": {
          "builder": "@angular-devkit/build-angular:dev-server",
          "options": {
            "browserTarget": "web:build",
            "proxyConfig": "apps/web/proxy.conf.json",
            "open": true
          }
   ...
    }
}

```

接下来提交代码，检验成果

生成日志：

我创建2个脚本命令：

```json
"scripts": {
...
"release": "standard-version",   // 配合[standard-version](https://github.com/conventional-changelog/standard-version)其他参数
"publish": "standard-version && git push --follow-tags origin master"   // 一键生成日志打推送远程仓库
}
```

第一次使用请用`npm run release -- --first-release`

预发布：`npm run release -- --prerelease`，携带`alpha`，`npm run release -- --prerelease alpha`

更新版本：`npm run release -- --release-as minor` [major, minor, patch]，或者直接写版本`npm run release -- --release-as 1.1.0`

到这里就结束，接下来就完成以前工作。敬请期待吧。。。

> 如果你看到这个文章，用的`vscode 1.40`以上版本，会发现`Angular 8 Snippets - TypeScript, Html, Angular Material, ngRx, RxJS & Flex Layout v8.0.10`这个插件失效，**解决方案**：windows用户找到这个地址`C:\Users\<YOUR USERNAME>\.vscode\extensions\mikael.angular-beastcode-8.0.10\snippets `，[替换](https://github.com/pawelzwronek/VSCode-Angular-TypeScript-Snippets/tree/3dc2c349d776322de7712b8835a1f2b1694a866f/snippets)这里4个文件，有人已经发起了[pr](https://github.com/BeastCode/VSCode-Angular-TypeScript-Snippets/pull/119)，作者正在外面旅游。
