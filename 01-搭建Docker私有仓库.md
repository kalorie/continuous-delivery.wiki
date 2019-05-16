# 服务器环境

* Jenkins作为持续集成服务器，地址是`192.168.0.10`；
* Nexus作为Docker私有仓库，地址是`192.168.0.20`。

# Nexus

## Nexus Storage

首先创建一个文件类型的Blob store用于存储Docker镜像文件，因为镜像文件可能比较大，需要使用较大磁盘空间。

![blob-store](images/blob-store.png)

注意目录需要首先创建好，并将拥有者设置为`nexus:nexus`。

## Repository

创建一个repo group，命名为docker-group，包含以下两个库：

* docker-hosted：用于保存本地开发推送上来的镜像文件，存储选择上面创建的docker blob，暴露HTTP端口`17080`给反向代理服务器，以便docker客户端能够正确访问；
* docker-hub：用于下载外网的镜像文件，存储选择上面创建的docker blob。
* docker-group：包含上面两个库的逻辑组，需要暴露HTTP端口（这里选用`18090`）给反向代理服务器，以便docker客户端能够正确登录。

对于docker-hub的配置需要按照下图进行，含义参见[Proxy Repository for Docker](https://help.sonatype.com/repomanager3/private-registry-for-docker/proxy-repository-for-docker)。

![docker-proxy](images/docker-proxy.png)

## 配置SSL代理

使用Nginx作为反向代理，端口映射关系如下：

* Nginx[6789] - docker-group[18090]
* Nginx[7899] - docker-hosted[17080]

可选操作，为了后续能够让docker client使用IP访问，首先要修改`/etc/pki/tls/openssl.cnf`配置文件，在`[v3_ca]`一节中增加以下配置：

```
subjectAltName = IP:192.168.0.20
```

当然也可以使用域名，但还需要配置DNS或者修改`/etc/hosts`文件。

然后生成证书，同时提供给8081端口、docker-group以及docker-hosted使用：

```
openssl req -x509 -nodes -days 5000 -newkey rsa:2048 -keyout /etc/nginx/ssl/nginx.key -out /etc/nginx/ssl/nginx.crt
```

```
Country Name (2 letter code) [AU]:
State or Province Name (full name) [Some-State]:
Locality Name (eg, city) []:
Organization Name (eg, company) [Internet Widgits Pty Ltd]:
Organizational Unit Name (eg, section) []:
Common Name (e.g. server FQDN or YOUR name) []:192.168.0.20
Email Address []:
```

在`/etc/nginx/conf.d/`目录下创建`ssl.conf`文件，内容如下：

```
server {
    listen 443 ssl;
    server_name 192.168.0.20;

    ssl_certificate /etc/nginx/ssl/nginx.crt;
    ssl_certificate_key /etc/nginx/ssl/nginx.key;

    location / {
        proxy_pass http://127.0.0.1:8081/;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto "https";
    }
}

server {
    listen 6789 ssl;
    server_name 192.168.0.20;

    ssl_certificate /etc/nginx/ssl/nginx.crt;
    ssl_certificate_key /etc/nginx/ssl/nginx.key;

    location / {
        proxy_pass http://127.0.0.1:18090/;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto "https";
        proxy_set_header Authorization "Basic YsRfsdfsdfs423vr33fdsZfhh23g2a==";
    }
}

server {
    listen 7899 ssl;
    server_name 192.168.0.20;

    ssl_certificate /etc/nginx/ssl/nginx.crt;
    ssl_certificate_key /etc/nginx/ssl/nginx.key;

    client_max_body_size 1G; # 上传大镜像文件

    location / {
        proxy_pass http://127.0.0.1:17080/;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto "https";
        proxy_set_header Authorization "Basic YsRfsdfsdfs423vr33fdsZfhh23g2a==";
    }
}
```

注意`Authorization`一行的设置，由于Docker的一个bug，在Jenkins任务中调用docker命令将无法推送镜像文件（直接在命令行中调用没有问题），当前只能在通信过程中硬编码验证信息，密码是使用`docker login`登录之后在`~/.docker/config.json`文件中生成的数据。

```json
{
    "auths": {
        "192.168.0.20:6789": {
            "auth": "YsRfsdfsdfs423vr33fdsZfhh23g2a=="
        },
        "192.168.0.20:7899": {
            "auth": "YsRfsdfsdfs423vr33fdsZfhh23g2a=="
        }
    },
    "HttpHeaders": {
        "User-Agent": "Docker-Client/18.03.1-ce (linux)"
    }
}
```

## 禁用IPv6

将`/etc/hosts`中的IPv6设置注释掉。

## 配置防火墙

```
# HTTPS端口，代理供Nexus访问
firewall-cmd --permanent --add-port=443/tcp

# docker-group访问端口
firewall-cmd --permanent --add-port=6789/tcp

# docker-hosted访问端口
firewall-cmd --permanent --add-port=7899/tcp

firewall-cmd --reload
```

## 配置selinux

```
# 允许nginx监听指定端口
semanage port -a -t http_port_t -p tcp 6789
semanage port -a -t http_port_t -p tcp 7899

# 允许httpd连接
setsebool -P httpd_can_network_connect 1
```

配置完后重启。

# 持续集成服务器

## 配置docker信任Nexus主机证书

将Nexus服务器上生成的`ngxinx.crt`文件拷贝到`/etc/docker/certs.d/`目录下，根据对应的访问端口创建目录：

```
/etc/docker/certs.d
        |-- 192.168.0.20:6789
        |           |-- nginx.crt
        |-- 192.168.0.20:7899
                    |-- nginx.crt
```

端口号是Nexus服务器上反向代理的HTTPS监听端口。

## 使用docker客户端登录

```
docker login 192.168.0.20:6789
docker login 192.168.0.20:7899
```

登录成功后会在`~/.docker/`目录下生成一个`config.json`文件，里面包含有加密的登录信息。

## 列出下载的镜像

```
curl -k https://<user>:<pwd>@192.168.0.20:6789/v2/_catalog
```

## 拉取镜像

注意系统时间需要与正常时间保持一致，否则在与docker-hub通信过程中会提示证书过期的异常，可以使用ntp服务修正。

```
docker pull 192.168.0.20:6789/hello-world
```

若成功则应在屏幕显示`Hello, World`，且在Nexus库中有对应的镜像文件。

## 推送镜像

下面使用的是一个使用gitbook发布电子书的镜像文件，首先需要更改第一行的镜像下载地址：

```docker
FROM 192.168.0.20:6789/node:8.9
LABEL maintainer="KLR <prefix614@gmail.com>"

ARG GITBOOK_VERSION=3.2.3

RUN npm install gitbook-cli -g \
    && gitbook fetch $GITBOOK_VERSION \
    && gitbook install
```

在`Dockerfile`文件所在目录生成镜像：

```
# -t表示镜像名称
docker build -t node-gitbook .
```

查看生成的镜像：

```
docker images
```

为了能够推送，需要为镜像设置tag，包括namespace，注意推送地址端口为7899而不是6789：

```
docker tag <imageId> 192.168.0.20:7899/<namespace>/node-gitbook:latest
```

调用`push`命令推送：

```
docker push 192.168.0.20:7899/<namespace>/node-gitbook:latest
```

# 可能出现的问题及解决方法

## 镜像下载超时

一种方式是使用阿里云或者DaoCloud的镜像加速器直接下载，然后再使用`tag`命令推送到私有仓库；另外一种方法是在Nginx代理中设置超时时间：

```
proxy_read_timeout 6000;
```

当然实际效果有待确认。

## 401认证失败

需要检查Nginx配置中相应的代理配置，其Base64编码的登录密码是否正确。

```
proxy_set_header Authorization "Basic YsRfsdfsdfs423vr33fdsZfhh23g2a==";
```

# 参考资料

* **[Private Registry for Docker](https://help.sonatype.com/repomanager3/private-registry-for-docker)**

* **[Inbound SSL - Configuring to Serve Content via HTTPS](https://help.sonatype.com/repomanager3/security/configuring-ssl#ConfiguringSSL-InboundSSL-ConfiguringtoServeContentviaHTTPS)**

* **[How To Create an SSL Certificate on Nginx for Ubuntu 14.04](https://www.digitalocean.com/community/tutorials/how-to-create-an-ssl-certificate-on-nginx-for-ubuntu-14-04)**

* **[Run Behind a Reverse Proxy](https://help.sonatype.com/repomanager3/installation/run-behind-a-reverse-proxy#RunBehindaReverseProxy-nginx-makesurenginxiscompiledusingthe--with-http_ssl_moduleoption)**

* **[Docker Repository Configuration and Client Connection](https://support.sonatype.com/hc/en-us/articles/115013153887-Docker-Repository-Configuration-and-Client-Connection)**

* **[搭建docker私有仓库](https://blog.csdn.net/gqtcgq/article/details/51163558)**

* **[Failed tls handshake. Does not contain any IP SANs](https://serverfault.com/questions/611120/failed-tls-handshake-does-not-contain-any-ip-sans)**

* **[connect() failed (111: Connection refused) while connecting to upstream](https://serverfault.com/questions/317393/connect-failed-111-connection-refused-while-connecting-to-upstream)**

* **[error parsing HTTP 404 response body: invalid character '<' looking for beginning of value docker](https://stackoverflow.com/questions/44697430/error-parsing-http-404-response-body-invalid-character-looking-for-beginnin)**

* **[解决Nginx的connect() to 127.0.0.1:8080 failed](https://blog.csdn.net/oydaybreak/article/details/46594639)**

* **[x509: certificate is not valid for any names](https://github.com/docker/for-linux/issues/248)**

* **[NGINX: upstream timed out (110: Connection timed out) while reading response header from upstream](https://stackoverflow.com/questions/18740635/nginx-upstream-timed-out-110-connection-timed-out-while-reading-response-hea)**

> Jenkins中调用docker命令无法推送镜像

* **[Docker registry mirror not used](https://stackoverflow.com/questions/42143395/docker-registry-mirror-not-used)**

* **[add anonymous read access support for docker repositories](https://issues.sonatype.org/browse/NEXUS-10813)**
