准备

本机安装git

git上建立仓库

采用git bash

1. 右键→选择Git Bath Here  
2. git init （在当前文件夹下初始化一个git仓库）
3. git add . （将当前工作区的所有文件存放到暂存区）
4. 输入：git commit -m "first"（引号里面是备注信息；此命令作用：将暂存区中存放的文件提交到git仓库）
5. 输入：git remote add origin https://github.com/XXXXX/XXXX.git （将本地代码库的当前分支与远程的git代码库相关联）
6. git push -u origin master (把当前分支推送到远程的代码库；下面标红的100% 提示你进度。)

如果第六步不成功
需要执行git pull --rebase origin master 将git上的文件拉到本地后
再执行git push -u origin master

成功done
