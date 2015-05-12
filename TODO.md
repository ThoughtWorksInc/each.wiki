# 待办工作

## 讨论

目前我们需要给几个主要方法改名。该改叫什么呢？还请踊跃发言：https://github.com/ThoughtWorks-Xi-an-Scala-Camp/scalaz-monad-factory/issues/1

此外，对本项目的API设计有想法的同学，请随时建立新的issue进行讨论。

## 开源项目配置

### 增加版权申明信息

包括以下内容：

* 增加`LICENSE`文件
* 在所有源文件顶部增加版权申明的注释
* 在`build.sbt`中增加版权相关配置

有兴趣的同学请直接把 https://github.com/ThoughtWorks-Xi-an-Scala-Camp/scalaz-monad-factory/issues/4 分配给自己。

### 撰写文档

首先，应增加`README.md`，其中包括以下内容：

* 介绍`scalaz-monad-facory`的设计目的和动机
* 提供简单的例子介绍`scalaz-monad-factory`的用法
* 安装部署指南

然后，还需要撰写并生成Scaladoc，上传到`gh-pages`分支。

最后，如果有其他教程或者文档，也上传到`gh-pages`分支。

有兴趣的同学请在 https://github.com/ThoughtWorks-Xi-an-Scala-Camp/scalaz-monad-factory/labels/documentation 中领取任务。

### 持续集成

对于这种小型开源项目，一般用Travis CI配置持续集成。

有兴趣的同学请直接把 https://github.com/ThoughtWorks-Xi-an-Scala-Camp/scalaz-monad-factory/issues/3 分配给自己。

### 发布

在我们完成全部功能后，我们会发布`scalaz-monad-factory`的第一个版本。届时我们可能会把仓库移到 https://github.com/thoughtworks 下，然后发布到sonatype仓库和Maven中心仓库。

我们需要和ThoughtWorks总部联系以获得这些权限。

有兴趣的同学请直接把 https://github.com/ThoughtWorks-Xi-an-Scala-Camp/scalaz-monad-factory/issues/6 分配给自己。

## 编码

目前的原型已经能支持Scala大概一半的语法。但目前只有两个测试用例。

### 已有功能的测试用例

对于现在已经支持的功能，我们需要补充测试用例。

为了编写测试用例，你需要学习Scala基本语法，以及scalaz。

这些功能包括：if语句、方法调用、代码块、`val`和`var`变量申明、`try`语句、`new`表达式、变量引用、`this`、`super`、`import`等。

有兴趣的同学请在 https://github.com/ThoughtWorks-Xi-an-Scala-Camp/scalaz-monad-factory/labels/test%20case 中领取任务。

### 新功能的测试用例和实现

对于现在不支持的功能，我们需要先编写测试用例，然后补上实现。

为了实现新功能，你需要学习Scala基本语法、scalaz、宏、以及`Transformer.scala`文件内部代码的组织方式。

这些功能包括：`class` / `object` / `def` 、`while`语句、`=`赋值语句、`match`/`case`语句、注解、`return`语句、`throw`语句。

有兴趣的同学请在 https://github.com/ThoughtWorks-Xi-an-Scala-Camp/scalaz-monad-factory/labels/task 中领取任务。
