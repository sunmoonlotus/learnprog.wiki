# 简要说明
github是代码共享平台，作用有自身备份和找回各个版本（你记录在此的每一次的版本），以及与小伙伴们共享协作
# 安装说明
 **1. 进入地址 https://help.github.com/articles/set-up-git/**     
 **2. 根据具体的操作系统选择分页，按照说明走**  
P.S.如图，选择红框内的分页：  
![](https://github.com/uniquey/way-to-use-github/blob/master/github/pages.jpg?raw=true)

### 下面以Windows为例展开：
 **1. 往下拉，找到setting up git板块，如图下红框所示，能下载windows版本的应用**  
![](https://github.com/uniquey/way-to-use-github/blob/master/github/download.jpg?raw=true)
或直接进入此页面下载：https://desktop.github.com/  
**2. 下载并安装，安装成功后桌面出现两个图标**  
![左面的icon为git shell，右边是git hub](https://github.com/uniquey/way-to-use-github/blob/master/github/icon.jpg?raw=true)  
git shell是输入命令式的，像window的cmd一样。git hub是图形模式的，像普通的软件一样。git hub相对好理解，笔者这边先不写了。笔者习惯用git shell，下面的使用说明会以 git shell作为展开

# 实际使用
## A.开始项目
比如某某python项目，告一段落或刚开始做个备份，等候上传
## B.在github上建项目
**1. 打开浏览器，输入 https://github.com ，看见首页，如下图：**  
![](https://github.com/uniquey/way-to-use-github/blob/master/github/homepage.jpg?raw=true)

**2. 点击右上角的用户头像，在展开的菜单中选择红框内那项‘Your Profile’**  
**3. 进入项目页面，这里有你所有的项目喔，点击‘repository’分页（红框），如下图，点击右上方的‘new’按钮**  
![](https://github.com/uniquey/way-to-use-github/blob/master/github/repository%20page.jpg?raw=true)

**4. 见下图  
![](https://github.com/uniquey/way-to-use-github/blob/master/github/create%20repository.jpg?raw=true)**
在第一个红圈内写上你项目名字（可与你在window内的文件夹不同名），然后点击第二个红圈内的按钮‘ create repository’

## C.上传代码
先简单说说新建完项目后进入的页面，这是个简单的教程来的，如下图：  
红圈内是你这个项目的所在地址，以后上传啊共享啊让人下载啊都是这地址（以后可以在该项目页面的右边模块找到的，不用特地记下来）；  
蓝框里面是第一次上传到空的repository所需要的指令，在git shell 中输入（还记得git shell不？就是那个最一开始下载安装后出现在桌面的图标之一喔），大家看到红色箭头了吧？教程里面只是演示，他只上传了read me这个文件，我们平时用的时候统一用箭头所指的‘git add --all'这个指令，意思是我所有文件都给我加上去！  
粉框里面的教程呢，是在你第一次上传到已经存在的repository（这个好像很难理解，就是你跟小伙伴通力协作的项目，别人起了个头了，你clone到你本地后做了修改，然后再传上来的时候就会遇到这种情况）；
![](https://github.com/uniquey/way-to-use-github/blob/master/github/push%20repository.jpg?raw=true)
**1. 打开 git shell，转移到你的项目所在地，如f:\study\share\way to use github**  
**2. 分别逐一输入以下指令：**
> _第一次上传_   
> *  `echo # studyjs >> README.md`
> *  `git init`
> *  `git add --all`
> *  `git commit -m "first commit"`
> *  `git remote add origin https://github.com/uniquey/studyjs.git`**(这里就是你自己文件的地址了)**
> *  `git push -u origin master`  
  
_第n次上传_  
> *  `git add --all`
> *  `git commit -m "commit message"`
> *  `git push -u origin master`  
