## 修改域名为自定义域名
1. 修改`/opt/rainbond/docker-compose.yaml`或者`/opt/rainbond/compose/`目录下的 yaml 文件中 环境变量参数 `EX_DOMAIN` & `HTTP_SUFFIX_URL`，将其修改为你的所需配置的域名
2. 修改数据库 ```docker exec rbd-db mysql -e 'use console;update region_info set httpdomain="自定义域名"'```
3. ```dc-compose up -d```