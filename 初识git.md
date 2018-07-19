**Git是目前世界上最先进的分布式版本控制系统**
# 一、创建版本库
版本库又名仓库(repository)，可以简单的将其理解成一个目录，这个目录里的所有文件都可以被Git管理起来，Git可以跟踪每个文件的修改、删除。

1. 创建一个空目录
   ```
   $ mkdir gittest
   $ cd gittest
   $ pwd
   /home/rliu/gittest/.git/
   ```
2. 初始化仓库

   通过 `git init`命令把这个目录初始化成为一个Git仓库
   ```
   $ git init
   初始化空的Git版本库于/home/riu/gittest/.git/
   ```
   至此，一个空的仓库建好了，而且仓库目录下多了一个.git目录，该目录就是Git用来跟踪版本库的。
