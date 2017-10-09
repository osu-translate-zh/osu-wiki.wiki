# osu! 中文翻译指南

（discord invite url）（some banners）

## 组织介绍

osu-translate-zh（osu! 中文翻译组织）是由玩家自发参与和贡献的翻译组织，负责 osu! 官方中文翻译工作。

翻译的内容包括 `osu!` 新客户端（`osu!lazer`），`osu-web` 和 `osu-wiki`。其中：

- `osu!lazer` 正在开发中，i18n（国际化）相关的功能未完成，客户端的翻译工作将会在相关功能完成后开始。
- `osu-web` 目前官网页面的翻译与开发进度保持一致，会以每个月补丁的形式增加新的翻译或者修订已有的翻译。
- `osu-wiki` 是翻译工作的重点，wiki 中有大量新增的内容和大量过时的内容需要翻译，精简，修订和补充。

翻译的语言包括简体中文（zh-cn），繁体中文（zh-hk 和 zh-tw），其中也包括粤语（zh-yue）。
翻译组织的大部分成员来自中国大陆，简体中文的翻译是最先进行的。
简体中文的文章会用工具转换为繁体，再通过人工审阅的方式修订最终的翻译。
粤语相关的翻译问题正在讨论中。

为了在相互交流中产生流畅易读的中文翻译，我们成立了 osu! 中文翻译组织，希望提供一个和谐的讨论环境。

osu! 中文翻译组织欢迎**任何人**参加到翻译工作中，特别是有 wiki 翻译经验或者对 osu! 有相当程度的了解的玩家。
如果你没有这方面的特长，请不用担心，你也可以加入我们贡献一份的微薄之力，我们会安排合适你的相对轻松的工作。

## 工作流程

在介绍 osu! 中文翻译的翻译流程之前，我们假定你对 git（分布式版本控制软件）和 github（代码托管平台）有一定的了解，包括：
- 创建了自己的 github 账号。（**必须**）
- 理解 github 的工作流（workflow）。
- 电脑上安装了 git。
- 会使用 `git commit`，`git fetch`，`git checkout` 这些常用命令。

如果没有的话，请参阅下面的链接，一步步学习如何使用 git 和 github。

(some urls)

它们虽然看起来很高大上，甚至很复杂，但是学习它们带来的收益是巨大的，可以给极大的效率提升个人的组织的效率。

### 审阅流程

Reviewer 身份组的工作是审阅别人的翻译，留下自己的意见和建议。这与一般的 review 工作流没有区别。
你可以在 osu-translate-zh 的 [Pull Request 列表](https://github.com/osu-translate-zh/osu-wiki/pulls) 中查看需要 review 的 PR。
在 PR 中点击某个特定的 commit 或者点击 `Filed changes`，即可看到相关的修改。
鼠标移动到某行上，行首会出现一个`加号`，点击`加号`即可输入自己的评论（comment）。
输入后请点击 `start review` 或 `add review comment`。
完成审阅后，点击评论框中的 `Finish your review`，在右上角的文本框中输入总结性的评论，最后点击 `Submit review`，即完成了一次 review。

### 翻译流程

Translator 身份组的工作是翻译 wiki 中的文章。
翻译流程的几个关键点是：
- 翻译的 pull request 是由自己的仓库到组织的仓库，当我们在组织内 review 完成这篇翻译后，再从组织仓库 pull request 到 ppy 仓库。
这是为了将中文和其他的语言的翻译 PR 分开，互不干扰，以及自由地使用中文进行评论。
- 接下一篇翻译任务时，请在组织内新建一个对应的分支，这篇翻译的 pull request 的目标分支请设置为这个分支。
因为一篇文章对应于一个分支，翻译完成后我们会将组织中的这个分支 pull request 到 ppy 仓库。

比如，你想翻译 `Guides` 页面，需要先在组织中建立一个 `zh-guides` 分支，然后 fetch 组织仓库，新建一个本地分支，翻译文章，最后 push 到自己的仓库中，pull request 到组织仓库中。

下面详细讲解翻译流程：
1. fork 组织仓库，在 [osu-translate-zh/osu-wiki](https://github.com/osu-translate-zh/osu-wiki) 页面的右上角点击 fork 即可。

2. clone 自己的仓库到本地。执行 `git clone <url>` 命令。
自己仓库的 Git url 可以在自己仓库的页面上找到。

![clone url](http://wx2.sinaimg.cn/large/006fVPCvly1fkc5dzdh3dj30ag0760sz.jpg)

3. 在组织仓库中建立新的分支 `zh-guides`。

![create branch](http://wx4.sinaimg.cn/large/006fVPCvly1fkc5ct1l8pj30ag0760sz.jpg)

4. fetch 组织仓库，新建一个本地分支。
```
git remote add zh https://github.com/osu-translate-zh/osu-wiki.git
git fetch zh
git checkout -b zh-guides zh/zh-guides
```

5. 现在你可以进行翻译工作，完成后进行 commit，然后执行 push 命令提交到自己的仓库。
```
git add .
git commit -m "update zh.md"
git push -u origin zh-guides
```

6. 从自己的仓库 pull request 到组织仓库。注意两个分支相对应。

7. 进行 review 工作，最后这个分支会被合并进组织的 `zh-guides` 分支中。

8. 去 ppy 仓库 pull request 这个分支。到这一步，一般很快就会合并。

### 接管翻译流程

## 翻译指南

### 规则 Rules

## 文章风格 ASG

## 名词对照表

### github 贡献指南

### Commit message 规范

### Pull request 规范

## 其他说明

### 用户组
