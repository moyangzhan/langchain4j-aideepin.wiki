## 一、预安装列表
|  | | 必须 | 说明 |
| --- | --- | --- | --- |
| 1 | nodejs 16+ | 是 | |
| 2 | pnpm 8+ | 是 | |
| 3 | nvm | 否 | 建议安装以便管理不同版本的nodejs |


## 二、用户端开发
### 拉取代码
```
git clone https://github.com/moyangzhan/langchain4j-aideepin-web
```

### 安装依赖
```
cd langchain4j-aideepin-web
pnpm bootstrap
```

### 设置后端服务地址
修改根目录下 `.env` 文件中的 `VITE_GLOB_API_URL` 为你的实际后端口地址

> 如后端服务为远程地址，可使用nginx解决跨域问题
>
> nginx配置参考 [./docker-compose/nginx/nginx.conf](https://github.com/moyangzhan/langchain4j-aideepin-web/blob/main/docker-compose/nginx/nginx.conf)
>

### 进入开发
```
pnpm dev
```



## 三、管理端开发
管理后台与用户端共用一个后端服务

### 拉取代码
```
git clone https://github.com/moyangzhan/langchain4j-aideepin-admin
```

### 安装依赖
根目录下运行以下命令

```plain
pnpm bootstrap
```

### 设置后端服务地址
修改根目录下 `.env` 文件中的 `VITE_GLOB_API_URL` 为你的实际后端口地址

### 进入开发
```plain
pnpm dev
```



