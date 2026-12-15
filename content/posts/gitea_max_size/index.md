+++
date = '2026-09-13T23:26:02+08:00'
draft = true
title = 'Gitea_max_size'
+++

# Gitea 配置最大上传文件的大小

> [!NOTE]
> 下面的教程只在 gitea version 28.4.0 上验证过

在gitea中， 默认的文件上限是 50 M
我们自己的家里云存储那么大， 肯定不能浪费了。所以我们应该改配置之后为所欲为。

这是docker部署的版本， 如果你使用其他方式部署， 也是找到 `app.ini` 这个文件然后修改配置重启

- 进入 docker 容器

```bash
docker exec -it <你的容器id> /bin/sh
```

- 打开配置文件

```bash
vi /data/gitea/conf/app.ini
```

找到 `[repository.upload]` 部分

添加 `FILE_MAX_SIZE=50000` (这里的单位是 MB)

找到 `[attachment]` 部分

添加 `MAX_SIZE=50000`

- 退出并重启容器

```bash
exit

docker restart <你的容器id>
```

这样就顺利完成配置了
