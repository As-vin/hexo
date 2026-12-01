# Hexo博客安装

<!--<安装前需先安装Nodejs和git>-->

## Hexo安装

### hexo命令行安装

```bash
npm install -g hexo-cli
```

安装 Hexo 完成后，执行下列命令，Hexo 会在指定文件夹中新建所需要的文件。

```bash
hexo init <hexo>
cd hexo
npm install
```

初始化后，您的项目文件夹将如下所示：

```
.
├── _config.yml
├── package.json
├── scaffolds
├── source
|   ├── _drafts
|   └── _posts
└── themes
```

#### _config.yml

网站的 [配置](https://hexo.io/zh-cn/docs/configuration) 文件。 您可以在此配置大部分的参数。

#### package.json

应用程序的信息。 [EJS](https://ejs.co/), [Stylus](http://learnboost.github.io/stylus/) 和 [Markdown](http://daringfireball.net/projects/markdown/) 渲染引擎 已默认安装，您可以自由移除。 如果您想，可以稍后卸载它们。

#### scaffolds

[模版](https://hexo.io/zh-cn/docs/writing#模版（Scaffold）) 文件夹。 当您新建文章时，Hexo 会根据 scaffold 来创建文件。

#### source

资源文件夹。 是存放用户资源的地方。 除 `_posts` 文件夹之外，开头命名为 `_` (下划线)的文件 / 文件夹和隐藏的文件将会被忽略。 Markdown 和 HTML 文件会被解析并放到 `public` 文件夹，而其他文件会被拷贝过去。

#### themes

[主题](https://hexo.io/zh-cn/docs/themes) 文件夹。 Hexo 会根据主题来生成静态页面。



## 配置

**_config.yml**配置参考已有配置文件

### 安装部署插件

```bash
npm install hexo-deployer-git --save
```

### 克隆 Butterfly 主题

```bash
git clone https://github.com/jerryc127/hexo-theme-butterfly.git themes/butterfly
```

### 安装Pug 与 Stylus 渲染依赖

```bash
npm install hexo-renderer-pug hexo-renderer-stylus --save
```



### 清空缓存与旧网页文件

```bash
hexo clean
```

### 生成静态文件- 把 MD文档编译成静态 HTML 网页

```bash
hexo generate （简写：hexo g）
```

### 启动服务 

```bash
hexo server （简写：hexo s）
```

### 一键上传上线

```bash
hexo deploy （简写：hexo d）
```



```bash
hexo clean && hexo g && hexo d
hexo clean && hexo g && hexo s
```