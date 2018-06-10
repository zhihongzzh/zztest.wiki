将远程仓库（origin repository）中的项目下载本地（默认clone远程的master分支），还有一点需要注意，我们一般不会直接在master主分支上进行项目操作，那怎么办，可以在远程仓库中基于master分支建立一个develop分支，用于开发工作。

### 1. git branch –all 查看分支

     查看远程版本库和本地版本库中的分支信息，目前我本地只有一个分支，分支前面的“*”代表本地当前分支，远程仓库有两个分支，并且远程仓库当前分支为origin/master（即 远程仓库中的/master分支）：

### 2. git branch develop创建develop分支

### 3. git checkout develop切换到develop分支

     使用git checkout –b develop 一条语句来实现创建和切换到指定分支的操作

### 4. 保证本地develop分支最新

     通过执行git fetch（从远程仓库中拉取所有分支信息到本地），git rebase origin/develop（将拉取的origin/develop的内容合并到本地当前分支），这样就保证当前分支develop同步于远程分支。

### 5. 基于本地develop创建你自己的开发分支

  此处再次重申，创建你自己的开发分支一定要以develop为基础。 
我们通过git checkout -b feature/2来创建属于我们自己的第一个开发分支（develop开发分支属于大家的），其中“feature”一般为约定俗成的名字,“2”为项目组为你分配的Issues号码，如下图，暂时我们不管Issues操作，只需要知道你任务分支的编码就可。

### 6. 进行你该干的事情吧

 真正属于我们的开发分支已经创建完了，现在你可以为所欲为的修改你的代码了。

### 7. 将你修改的内容提交到本地版本库

   (1) 新增或修改完内容后通过git status查看一下本地版本库状态 

   (2) 按照提示,执行git add . (不要忘记后面的”.”哦) 添加当前工作目录文件到暂存区，如果想从暂存区回退到工作目录，可以使用git reset

   (3) 执行git commit –m ‘close #2’命令将暂存区内容添加到本地仓库，close #2为约定俗成的，即关闭我们当前分支的任务，这只是一个说明代表我们完成了该分支，如果关闭需要进行其他动作，在这，我需要说明一下commit提交方式，git commit -m ‘close #your branch number’①每次使用该语句都会在本地生成一份commit信息，可以通过git log 查看， git commit –amend –no-edit②使用该语句不会创建新的commit信息，会在上一个commit基础上进行覆盖提交，当然，这些commit信息会随着后续push操作，将commit信息随着版本分支一同上传到远程repository，所以要根据自身项目情况决定（通常是第一次commit执行①，以后commit执行②）： 

### 8. 再次保证你当前分支版本为最新的

      通过执行git fetch -p（从远程仓库中拉取所有分支信息到本地，-p就会在本地删除远程已经删除的分支），git rebase origin/develop（将拉取的origin/develop的内容合并到本地当前分支），这样就保证当前分支同步于远程develop分支。

### 9.  将你的分支提交到远程仓库

      通过执行git push origin feature/2将此分支提交到远程仓库，如果已经提交过，在保证你的版本库最新的情况下执行git push origin feature/2 –f 

### 10. 将远程仓库中你的分支合并到远程仓库的develop中（origin/develop）

    一般由管理员或开发经理负责，统一在github上进行操作。

### 11. 解决冲突
  
   果远程仓库的develop分支和我们修改了同一个文件，在调用git rebase origin/develop 
命令时就会存在冲突的情况

   (1) 找到冲突文件，并删除冲突内容，主要是<<<<，==== ，>>>>三行的内容 

   (2) 执行git add . 命令 

   (3) 执行git rebase –continue

### 12.  如何用本地版本库文件覆盖工作目录文件

     git checkout – bad_filename 可以指定分支，默认为当前分支

### 13.  将commit到本地版本库的内容撤销

     通过git log找到要退回的sha（commit后面的一长串字符），记住一定是要退回的sha，不是当前的sha，执行git reset sha（commit后面的一长串字符）
