# Introduction #

Add your content here.


# Details #
# 查看提交信息 #
用id再看git show XXXX就可以看到那次提交的信息了

# 代理设置 #
```
 git config --global http.proxy 'http://xx:xx@xx.xx.com:8080'
```

# 版本操作苻 #
```
        tag^表示父版本、tag^^表示父版本的父版本, tag~4表示4代前的祖先
        master@{yesterday} 昨天的master版本
        master@{"1 week ago"} 一个星期前的版本
```

# 修改未commit的库操作 #
> git rm -r --cached .
> git commit --amend 修改最近一个commit

# 查看日志 #
> git log [v1..v2] [path](path.md)   一般查看
> git log -S'search'       查找修改内容，注意是源代码中的内容
> git log --pretty=oneline  这个好看一些

# Sign-off #
```
    developer>git format-patch master --stdout > my.patch
    signoff>git apply --stat my.patch
    signoff>git apply --check my.patch
    signoff>git am --signoff < my.patch
```

# merge #
```
$ git merge --squash another
$ git commit -m "message here"
```
--squash选项的含义是：本地文件内容与不使用该选项的合并结果相同，但是不提交、不移动HEAD，因此需要一条额外的commit命令。其效果相当于将another分支上的多个commit合并成一个，放在当前分支上，原来的commit历史则没有拿过来。
# ssh key
error:Agent admitted failure to sign using the key.
ssh-add 添加一下本地私钥
把私钥 chmod 600
#push
```
git push ssh://xxx@0.0.0.0:29418/platform/frameworks/webview HEAD:refs/for/xxx5.1_trunk
```
branch name `xxx5.1_trunk` get from `git branch -r`

## 切换到需要提交的分支
```
git checkout -b local_branch --track korg/remote_branch
git pull
```
