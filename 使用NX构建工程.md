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








