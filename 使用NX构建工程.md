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


