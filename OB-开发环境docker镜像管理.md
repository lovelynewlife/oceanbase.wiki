# OB 开发环境docker镜像管理
OB开发环境镜像上传了dockerhub管理：

安装完成OB开发依赖，Python依赖打包为镜像，pull下来之后直接进行ob源码pull，compile，安装all-in-one部署即可。

Centos7 Environment(Recommended)
```bash
docker pull zcylovelynewlife/ob_env_centos7:v3
```
Ubuntu20.04 Environment
```bash
docker pull zcylovelynewlife/ob_env_ubuntu2004:v3
```

docker部署命令

```bash
docker run -itd --name centos4ob --privileged=true -p 3022:22 -d zcylovelynewlife/ob_env_centos7:v3 /sbin/init "while true;do echo hello world;sleep 10;done"
docker run -itd --name ubuntu4ob --privileged=true -p 3023:22 -d zcylovelynewlife/ob_env_ubuntu2004:v3 /sbin/init "while true;do echo hello world;sleep 10;done"
```

统一了all-in-one版本，目前镜像/root目录下已经下载了all-in-one安装包，只需要根据提示安装即可。