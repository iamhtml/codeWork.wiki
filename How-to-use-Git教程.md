# **快览：**
初始化（把一个文件夹变成）一个Git仓库，使用`git init`命令。

添加文件到Git仓库，分两步：
第一步，使用命令`git add <file>`，注意，可反复多次使用，添加多个文件；

第二步，使用命令`git commit -m` +"英文注释"，完成。

---

# **1.安装及设置用户名**
查看git里的各种参数，包括用户名和邮箱等信息
`$ git config --list`

Unix的哲学 “没有消息就是好消息“，设置后没有反馈就是没问题
设置全局用户名
`$ git config --global user.name "Your Name"`

设置全局邮箱
`$ git config --global user.email "email@example.com"`

p.s 如何复制粘贴文本？ 
在git bash中右键 - 属性（option） - Keys里确认勾选 Copy and Paste，保存回到git bash中，复制按Ctrl+Insert，粘贴按Shift+Insert

---

# **2.创建版本库**
**选择一个合适的地方，创建一个空目录**
`$ mkdir learngit`

`cd`命令用于进入文件夹
`$ cd learngit`

`pwd`命令用于显示当前目录
`$ pwd`
/Users/Jophy/learngit
在我的Windows电脑上，这个仓库位于/Users/Jophy/learngit

**通过git init命令把这个目录变成Git可以管理的仓库：**
$ git init
Initialized empty Git repository in /Users/Jophy/learngit/.git/
如果你没有看到.git目录，那是因为这个目录默认是隐藏的，用`ls -ah`命令就可以看见。

---

# **3.把文件添加到版本库**
创建一个readme.txt文本文件
一定要放到`learngit`目录下（子目录也行），因为这是一个Git仓库

第一步，用命令git add告诉Git，把文件添加到仓库：
`$ git add readme.txt`

第二步，用命令git commit告诉Git，把文件提交到仓库：
`$ git commit -m "wrote a readme file"`

会提示这些：
[master (root-commit) cb926e7] wrote a readme file
 1 file changed, 2 insertions(+)
 create mode 100644 readme.txt

# **4.时光机穿梭**
要随时掌握工作区的状态，使用`git status`命令。

如果git status告诉你有文件被修改过，用`git diff`可以查看修改内容。


## **工作区和暂存区**
Git和其他版本控制系统如SVN的一个不同之处就是有暂存区的概念。

**工作区（Working Directory）**
就是你在电脑里能看到的目录，比如我的learngit文件夹就是一个工作区

**版本库（Repository）**
工作区有一个隐藏目录.git，这个不算工作区，而是Git的版本库。

Git的版本库里存了很多东西，其中最重要的就是称为stage（或者叫index）的暂存区，还有Git为我们自动创建的第一个分支master，以及指向master的一个**指针**叫HEAD。

**需要提交的文件修改通通add放到暂存区，然后，一次性提交commit暂存区的所有修改。**


## **撤销修改**
场景1：当你改乱了工作区某个文件的内容，想直接丢弃工作区的修改时，用命令git checkout -- file。

场景2：当你不但改乱了工作区某个文件的内容，还添加到了暂存区时，想丢弃修改，分两步，第一步用命令git reset HEAD file，就回到了场景1，第二步按场景1操作。

场景3：已经提交了不合适的修改到版本库时，想要撤销本次提交，参考版本回退一节，不过前提是没有推送到远程库。


## **版本回退**
HEAD指向的版本就是当前版本，因此，Git允许我们在版本的历史之间穿梭，使用命令`git reset --hard commit_id`。

穿梭前，用`git log`可以查看提交历史（查看commit_id），以便确定要回退到哪个版本。

**要重返未来，用git reflog查看命令历史，以便确定要回到未来的哪个版本。**

【有的时候卡住了无法输入，按ESC也没用，可以按键盘q键，退出现在的模式继续打代码】

## **删除文件**
命令git rm用于删除一个文件。如果一个文件已经被提交到版本库，那么你永远不用担心误删，但是要小心，你只能恢复文件到最新版本，你会丢失最近一次提交后你修改的内容。
示例：
`$ git rm test.txt`
rm 'test.txt'
`$ git commit -m "remove test.txt"`
[master d17efd8] remove test.txt
 1 file changed, 1 deletion(-)
 delete mode 100644 test.txt


---
# **远程仓库**

第1步：创建SSH Key。在用户主目录下，看看有没有.ssh目录，如果有，再看看这个目录下有没有id_rsa和id_rsa.pub这两个文件，如果已经有了，可直接跳到下一步。如果没有，打开Shell（Windows下打开Git Bash），创建SSH Key：

$ ssh-keygen -t rsa -C "youremail@example.com"
你需要把邮件地址换成你自己的邮件地址，然后一路回车，使用默认值即可，由于这个Key也不是用于军事目的，所以也无需设置密码。

如果一切顺利的话，可以在用户主目录里找到.ssh目录，里面有id_rsa和id_rsa.pub两个文件，这两个就是SSH Key的秘钥对，id_rsa是私钥，不能泄露出去，id_rsa.pub是公钥，可以放心地告诉任何人。

第2步：登陆GitHub，打开“Account settings”，“SSH Keys”页面：

然后，点“Add SSH Key”，填上任意Title，在Key文本框里粘贴id_rsa.pub文件的内容：
GitHub允许你添加多个Key。假定你有若干电脑，你一会儿在公司提交，一会儿在家里提交，只要把每台电脑的Key都添加到GitHub，就可以在每台电脑上往GitHub推送了。