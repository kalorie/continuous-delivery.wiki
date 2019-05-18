# 环境说明

* GitLab作为Git版本库；
* Jenkins作为持续集成服务器；
* Nexus作为私有Docker仓库。

# 整体流程

![ci-tag.png](images/ci-tag.png)

根据测试和效率的需要，将Jenkins job分为两类：

* 一类是仅包括自动化测试的job（上图中的橙色图例），目的是能够快速定位错误的代码，每一次提交（或推送）代码都会触发一次构建过程，一旦失败，则说明上一次提交的代码有错误，这样可以避免在后面全面测试时无法准确定位问题；因为每一天的代码提交是非常频繁的，因而每天也会执行多次，所以执行速度必须足够快。

* 另一类是需要进行人工测试的job（上图中的红色图例），即经过上一步初步的自动化验证后，需要发布整个项目并进行部署，以进行一些必要的手工测试。这一类job因为还包含打包和上传等操作，因而速度较慢，一般每隔一段时间执行一次，比如一到两天；经过了测试人员验证之后，最终产生的文件会保存到服务器上，便于重现以及实施人员直接取用更新。

**只有经过测试人员测试通过的版本才可以提供给现场实施人员进行更新。**

设置标签的目的：

* 迅速检出上一次完整测试过的版本，因为在同一版本（号）下会有多次构建，即便因为疏忽导致最后的文件被覆盖（因为是同一版本号），也可以通过标签方便地找回最后一次正确的版本，标签格式为`build-<yyyyMMdd>.<HHmm>_<hash>`；

* 即便错误地上传了部署文件，也可以通过标签方便地找到，或者在Jenkins中根据标签直接从上一次成功的提交记录重新构建；

* 任何一次成功的构建都可能作为发布候选，因此需要设置标签加以识别。

仅在构建失败的情况下发送通知邮件。

完整构建成功之后（红色），对应标签下的所有提交记录需要合并到主分支。

# 分支管理策略

参考[本文](https://nvie.com/posts/a-successful-git-branching-model/)中的内容，每个项目都至少有两个分支：

* `master`：经过了充分测试，且包含所有历史信息，理论上只能在该分支上发布版本；
* `develop`：相当于集成分支，整合各开发人员提交的修改，但是这些修改并没有进行完整性的测试。

![branch-strategy](images/branch-strategy.png)

# 构建任务的设置

每一个项目至少包含以下任务：

* 轻量级构建任务，仅运行测试，如果没有测试，至少能够编译通过；每一次提交（或推送）就会运行；
* 完整构建任务，包含轻量级任务的目标，同时需要最后打包成文件，生成镜像文件，运行容器，上传构建生成的jar/war/zip等文件，上传docker镜像，设置标签；定时运行。

# 通用设置

## Jenkins

* 配置Credentials；
* 配置系统工具，包括Java/Maven/Gradle/Git等；
* 将任何`jenkins`用户需要读写的文件权限都设置为`jenkins:jenkins`，比如Maven的`settings.xml`，或者如有必要，将整个文件转移到Jenkins用户目录下，避开根目录是root用户的权限问题，然后重启Jenkins服务；
* GitLab中创建Jenkins用户，同样赋予`developer`角色权限，供Jenkins使用以检出和设置并推送标签；
* 填写git版本库URL时，由于需要在命令行中调用git命令推送标签，必须写明帐户信息，比如`http://<username>:<password>@<url>`；
* Git项目中若使用了子模块，需要进行额外设置：

![adv-submodule-setting](images/adv-submodule-setting.png)

## 邮件通知

填写必要的SMTP服务器和登录账号，注意某些邮件供应商要求登录账号和发送邮箱地址完全一致，因此Jenkins管理员邮件地址也需要与SMTP登录账号相同。

# 轻量级构建任务

## 自动触发构建

如果使用`post-commit`方式，虽然理想情况下可以马上触发构建，但也需要考虑以下问题：

* 内外网代码库地址不同；
* 断网情况下无法与服务器通信，除非将提交记录保存到本地。

上述两种情况使得`post-commit`脚本逻辑比较复杂，不便维护，因此改用推送触发构建的方式，即一旦有代码（可能包含多次提交）推送到服务器则立刻进行构建。

首先在Jenkins中创建用户，以便从GitLab访问Jenkins，该Jenkins用户能够运行构建任务，使用对应用户登录可以查看自己的API Token：

![jenkins-api-token](images/jenkins-api-token.png)

然后要在GitLab对应的项目中配置Jenkins的webhook，在**Setttings/Integrations**中设置，URL的格式为`http://<user>:<token>@<jenkins-webhook-url>`，选择**Push Events**的触发方式，忽略**Secret Token**，禁用**SSL Verification**。

![gitlab-webhook](images/gitlab-webhook.png)

而Jenkins的webhook地址在设置构建触发器时找到：

![jenkins-webhook-url](images/jenkins-webhook-url.png)

## 轮询

如果Git版本库不提供通知机制，则只能在Jenkins中设置轮询以尽量及时地进行构建，比如设置为每分钟扫描一次代码库（`* * * * *`）。

# 完整构建任务

> 完整脚本参见[docker.sh](https://github.com/kalorie/continuous-delivery/blob/master/docker.sh)。

## 执行目标

* 运行测试；
* 上传文件到Nexus；
* 生成容器镜像文件；
* 从镜像中创建容器运行；
* 上传镜像文件；
* 设置标签。

## 触发构建时间

比如设定工作日内每天下午17点构建一次，`H 17 * * 1-5`。

## 包含集成测试

完整测试同样需要包含集成测试，即轻量级构建任务中的内容。

## 镜像文件

大部分项目都是web应用，可以直接在Tomcat镜像基础上配置。

比如某个web项目会生成war文件，将该文件拷贝到Tomcat的webapps目录，其`Dockerfile`如下所示：

```
FROM 192.168.0.20:6789/tomcat:7.0.88-jre7

COPY project/build/libs/project-version.war /usr/local/tomcat/webapps/project.war
```

## 生成镜像文件

到`Dockerfile`所在目录执行以下命令，其中使用了Jenkins提供的环境变量`GIT_COMMIT`，表示最新一次检出的提交记录的hash值，不使用项目版本号的原因是其可能随时会变化，每一次变化都必须相应地修改Jenkins任务配置，使用hash也可以有效区分版本变更，较版本号而言更为精细。

为了便于管理，镜像文件版本还应包含时间戳。

```
hash=`echo $GIT_COMMIT | cut -c1-8`
ts=`date +%Y%m%d.%H%M%S`
tag="${ts}_$hash"
docker build -t <project-name>:$tag .
```

为了能在Jenkins中调用docker，还需要进行相应的权限设置，将`jenkins`用户加入到`docker`用户组中：

```
usermod -aG docker,jenkins jenkins
```

构建结束之后，执行`docker images`命令查看生成的本地镜像文件。

## 运行容器

生成镜像文件之后，就可以直接从该镜像创建容器运行，容器运行时需要将相应端口映射到宿主机以便从其他机器访问。

在没有容器编排工具的情况下，所有容器都会在持续集成服务器上运行，仅靠端口加以区分访问。

Tomcat容器运行时，需要注意分配的资源是否足够，避免容器内部出现内存溢出等问题。

```
# $tag是上一步生成的数值
# -p 9000:8080表示将容器的8080端口映射到宿主机的9000端口
docker run --name project -d -p 9000:8080 project:$tag
```

注意存在同名容器将无法启动，所以可以使用下面的命令停止和删除同名容器：

```
docker stop <container-name>
docker rm <container-name>
```

为了简单起见，将所有命令封装到一个脚本中：

```
project=$1

# Clean containers
docker stop $project
docker rm $project

# Clean images
docker images | grep $project | awk '{print $3}' | xargs docker rmi -f

# Image
hash=`echo $GIT_COMMIT | cut -c1-7`
ts=`date +%Y%m%d.%H%M%S`
tag="${ts}_$hash"

# 由于Dockerfile不在项目根目录，需要增加额外参数指定其路径和上下文
docker build -t $project:$tag -f $WORKSPACE/docker/Dockerfile $WORKSPACE

# Container
docker run --name $project -d -p 9000:8080 $project:$tag
```

在Jenkins构建任务中使用以下命令执行该脚本：

```
chmod +x ./*.sh
./docker.sh <project-name>
```

## 上传构建文件

调用构建工具的部署/发布任务实现，注意Jenkins任务名称必须与项目名称保持一致，否则最后生成的jar/war文件会以Jenkins任务命名从而导致`FileNotFoundException`。

```
# Maven
mvn deploy

# Gradle
gradle upload
# gradle publish
```

使用Maven部署时，首先需要在项目的`pom.xml`中加入发布配置信息：

```xml
<distributionManagement>
    <repository>
        <id>central</id>
        <name>Local Maven Release Repo</name>
        <url>http://192.168.0.20:8081/repository/maven-releases</url>
    </repository>
    <snapshotRepository>
        <id>snapshots</id>
        <name>Local Maven Snapshot Repo</name>
        <url>http://192.168.0.20:8081/repository/maven-snapshots</url>
    </snapshotRepository>
</distributionManagement>
```

其中的`repository.id`必须与全局的`settings.xml`文件中的`server.id`相对应，如下所示：

```xml
<settings>
    <servers>
        <server>
            <id>central</id>
            <username>user1</username>
            <password>passwd1</password>
        </server>
        <server>
            <id>snapshots</id>
            <username>user2</username>
            <password>passwd2</password>
        </server>
    </servers>
</settings>
```

对于Gradle，可直接引用[branstock](https://github.com/kalorie/branstock/blob/master/maven.gradle)中的`maven.gradle`文件，然后直接执行`gradle upload`即可。

注意为了降低磁盘占用，一般设置只保存一份快照版本文件。

综上，整个构建命令如下所示：

```
gradle clean build upload --info
```

## 上传镜像文件

```
docker tag <project>:<tag> 192.168.0.20:7899/<namespace>/<project>:<tag>
docker push 192.168.0.20:7899/<namespace>/<project>:<tag>
```

## 设置标签

因为标签中包含时间戳，为了与前面的标签保持一致，决定直接在命令行中设置和推送标签，因此`jenkins`用户需要具备推送权限。

```
git tag -a build-$tag -m "Built on $tag"
git push origin --tags
```

## 创建临时分支

该临时分支用于在后面进行合并操作时使用，临时分支以上述标签的值命名：

```
git checkout -b br-$tag
git push origin br-$tag
```

# 应用部署

一个项目一般包括应用代码和数据库，可以通过以下方式进行部署：

* 应用程序和数据库分别作为容器启动；
* 通过容器编排工具将其配置为服务进行发布。

如果不使用容器编排工具发布，则可以沿用之前集成测试中的数据库配置方案，使用固定IP进行连接；如果是使用容器编排工具，无论是Docker Swarm还是Kubernetes，都需要预先搭建集群，这在Jenkins中不能动态实现。

## Docker Swarm

思路与单独部署相同，不做赘述。

## Kubernetes



# 参考资料

* **[Version Numbers for Continuous Delivery with Maven and Docker](https://blog.philipphauer.de/version-numbers-continuous-delivery-maven-docker/)**

* **[Jenkins GitLab Plugin Configuration](https://github.com/jenkinsci/gitlab-plugin#global-plugin-configuration)**

* **[Jenkins配置邮件报错](https://blog.csdn.net/tt75281920/article/details/44945215)**

* **[Got permission denied while trying to connect to the Docker daemon](https://stackoverflow.com/questions/47854463/got-permission-denied-while-trying-to-connect-to-the-docker-daemon-socket-at-uni)**