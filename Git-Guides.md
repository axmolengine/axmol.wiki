## Git操作手册
### clone篇
通常是通过命令git clone来down仓库，但是由于国内访问github都比较慢，因此我们这里有个“离线下载”的思路，c4games组织下engine-x和engine-x-3rd我们已经在https://gitee.com/c4games 组织下创建了镜像（相当于我们的离线下载服务器），然后我们初次clone的时候就可以直接从gitee下载源码（国内100M宽带，clone速度都非常快），详细命令如下:  
clone主仓库: ```git clone https://gitee.com/c4games/engine-x```  
clone三方库: ```git clone https://gitee.com/c4games/engine-x-3rd```  
clone完成后，可通过如下方式修改为你实际fork的url地址:  
* 直接编辑.git/config文件，修改[remote "origin"]的url和pushurl后保存即可
* 通过命令修改:  
```sh
git remote set-url origin https://github.com/<your git acount>/engine-x
git remote set-url --push origin https://github.com/<your git acount>/engine-x
```  
  
**另外如果3方库engine-v5-3rd也通过gitee下载下来了，那么直接拷贝所有文件到```engine-x/external```目录下即可, 就不必再执行download-deps.py脚本了**

### PR篇
提交PR有两种方式
* 为了避免冲突，先通过github网络创建PR, 同步到主仓库代码到自己fork的分支, 再在自己分支上开发功能，可开发完成后，提交到自己分支，然后再网页上创建PR（合并到master仓库），并指定对应review人员，确保代码review过后由主仓库管理者merge即可
* 如果改动较小，可以直接通过网页操作在主仓库打开要修改的文件，点击右上侧“笔”按钮进行编辑，由于一般来讲，对主仓库没有提交权限，修改完成路一路点绿色按钮就可以创建PR了, 如果有写权限，则注意会有个单选按钮，请选择create new branch后再点击绿色按钮(Propose file change)，一路next即可创建PR
* Update: 更好的方案是，通过remote命令增加1个自己fork的remote
```sh
  git remote add halx99 https://github.com/halx99/engine-x
  # 切到主仓库master分支
  git checkout master
  # 同步一下原始仓库的master分支到本地master
  git pull origin master
  # 从master拉一个分支
  git branch patch-1
  # 切到patch1
  git checkout patch-1
  # 将patch-1 push到halx99远程分支patch-1
  git push halx99 patch-1
  # 之后去提PR即可
```

### Review篇
通常，可以再github网页上review代码，但如果想先合并PR在本地验证review，则可通过如下命令先merge远程pr到本地来跑代码验证:  
```sh
git fetch origin pull/219/head:pr219
git checkout pr219
```
或者直接合并远程PR到本地当前分支
```
git pull origin pull/219/head
```
其中219是PR的id, pr219是本地分支名称
