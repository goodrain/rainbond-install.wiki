## 域名自定义

可以指定自定义域名，此域名与后续应用的地址相关。
如果指定了自定义域名如 `test.example.com`,则需要添加对应的域名解析A记录。
```bash
test.example.com A <ip>
*.test.example.com A <ip>
```
ip可以为内网或公网ip。
如不指定，则会默认生成以goodrain.org为后缀的子域名。

## 镜像加速自定义

如果使用阿里云或者腾讯云等云服务商产品，推荐使用云服务商提供的镜像加速。
默认使用docker-cn进行镜像加速

## 如何配置自定义

```
git clone -b dev https://github.com/goodrain/rainbond-install.git
cd rainbond-install
# 编辑此文件即可 install/pillar/custom.sls
domain: www.example.com
registry-mirrors: https://registry.docker-cn.com
# 安装
./setup.sh install
```