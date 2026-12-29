# 云原生工业物联网云平台

[99源码网 · 项目介绍](https://ym.maptoface.com/archives/57368)

本项目基于 Wumei Smart，提供设备管理、状态查看和消息通信相关源码。控制台通过 HTTP 请求查询业务数据，通过 MQTT over WebSocket 接入消息服务。设备接入时应区分浏览器连接地址与后端连接地址。

| 组件 | 源码入口 | 开发环境 |
| --- | --- | --- |
| Vue 控制台 | [vue](vue/package.json) | [本地配置示例](vue/development.example) |
| 后端入口 | [WumeiSmartApplication](springboot/wumei-admin/src/main/java/com/ruoyi/WumeiSmartApplication.java) | HTTP 8080 |
| 设备业务 | [wumei-iot](springboot/wumei-iot) | MQTT TCP 1883 |
| 数据库 | [schema.sql](schema.sql) | MySQL，56 张表 |

## 本地搭建

1. 准备 JDK 8、Maven 3、MySQL、Redis 和支持 WebSocket 的 MQTT 服务。请使用隔离的测试实例。进入 MySQL 客户端，从项目根目录执行以下语句。

~~~sql
CREATE DATABASE `wumei-smart` CHARACTER SET utf8mb4;
USE `wumei-smart`;
SOURCE schema.sql;
~~~

2. 核对 [数据源](springboot/wumei-admin/src/main/resources/application-druid.yml) 和 [服务配置](springboot/wumei-admin/src/main/resources/application.yml)。设置环境变量 `DB_USERNAME`、`DB_PASSWORD`、`TOKEN_SECRET`、`MQTT_USERNAME` 和 `MQTT_PASSWORD`。令牌密钥请独立生成。使用非默认消息服务时设置 `MQTT_URL`。Redis 默认端口为 6379。
3. 在 springboot 目录执行 `mvn clean package -DskipTests`，通过 IDE 启动 WumeiSmartApplication。请先按本地环境建立管理员、菜单、角色及设备基础数据，空库不含原站配置。
4. 将 vue/development.example 复制为 vue/.env.development。核对 HTTP 和 WebSocket 地址，在 vue 下运行 `npm install`、`npm run dev`。前端变量对浏览器可见，请勿写入管理口令。地图展示需自行配置受域名限制的浏览器密钥。
5. 先用模拟设备和测试主题验证注册与状态上报，核对设备标识、主题和订阅权限。若列表正常但没有实时更新，请分别检查后端到代理的 TCP 连接、浏览器到代理的 WebSocket 连接。

## 公开版说明

本次整理调整了连接参数，移除了前端保存密码的逻辑、示例测试控制器、部署镜像及原站数据。仅包含应用层工程，不含硬件 SDK、固件和真实设备凭据。涉及代理管理权限的操作需要自行配置受保护的服务端接口。未完成设备联调或整套部署测试。

## 原项目运行截图

### 设备分布与运行概览

![设备分布与运行概览](docs/1.jpg)

### 设备管理列表

![设备管理列表](docs/2.jpg)

### 设备筛选与操作

![设备筛选与操作](docs/3.jpg)

### 后台记录查询

![后台记录查询](docs/4.jpg)

## 许可与署名

保留 Wumei Smart、RuoYi 和各组件原有署名。Vue 项目声明使用 [GPL 3.0](LICENSE)，自有新增内容按 [MIT](LICENSE-MIT) 提供，不改变上游许可。公开版配置和登录功能调整记录见上文。
