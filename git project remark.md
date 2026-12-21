# 框架项目开发说明



## 对开发人员



### 框架项目结构说明

1. 主体开发项目地址：https://gitee.com/taybct/spring-taybct
2. 需要开发的分支主要有两个：cloud（微服务） 和 single（单体）
3. 其他分支不要动，也不需要动
4. 工具包项目地址：https://gitee.com/taybct/spring-taybct-tools
5. 项目包项目没有微服务和单体的区分，开发的时候以 dev 为主开发分支

### 开发前

1. 先确认好，是开发的 cloud 还是 single，建议两个分支分两个文件夹，当作是两个项目来开发，不要搞混

2. 下载分支的命令：

   - cloud

     ```bash
     git cloud -b cloud https://gitee.com/taybct/spring-taybct
     ```

   - single 

     ```bash
     git cloud -b single https://gitee.com/taybct/spring-taybct
     ```

     

3. 下载好分支之后，请在本地创建好自己的开发分支，如：feat/cloud-xxx

   > xxx 可以是你的用户名

### 开发中

> https://gitee.com/taybct/spring-taybct 这个项目目前主要意义就是让 cloud 和 single 的提交可以利用 cherry pick 来复用代码

1. 开发多少功能，提交多少功能的代码/文件，不要一次性提交两个功能以上的代码/文件，这样更有利于后续的升级和维护
2. 不要使用`全局格式化`，或者全局的 `优化 import `，这种全局的操作，一般会由项目管理员来做，开发人员只需要提取代码就行
3. 项目默认是使用 `Gradle` 和 `Maven` 作为构建工具，请注意在开发过程中，要保持两个构建工具的代码一致，不要出现冲突，比如，在 Maven 添加了一个依赖，也在 Gradle 添加了同一个依赖

### 开发后

1. 在自己分支开发好之后，先拉远程的 coud 或者 single 代码，然后把本地的代码合并到本地，再提交，不要直接提交
2. 本地的开发分支，非必要请不要提交到远程仓库

... 待续

