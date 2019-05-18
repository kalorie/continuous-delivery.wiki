# 安装启动

直接通过Docker镜像安装和启动，编写Unit文件实现服务的自启动：

```
docker run --name gerrit -p 9090:8080 -p 29418:29418 -v gerrit-git-volume:/var/gerrit/git -v gerrit-index-volume:/var/gerrit/index -v gerrit-cache-volume:/var/gerrit/cache -d gerritcodereview/gerrit
```

打开浏览器访问地址`http://localhost:9090/gerrit`可以看到页面。

![open-gerrit](images/open-gerrit.png)