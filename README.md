# 农产品销售系统

一个基于 Spring Boot + MyBatis-Plus + Vue 的农产品销售管理系统。项目面向农产品线上展示、交易和后台运营管理场景，包含用户端、农户/商家、管理员等角色相关功能，可用于课程设计、毕业设计或农产品电商类系统原型开发。

## 项目简介

系统围绕农产品销售业务构建，前台提供商品浏览、分类查询、购物车、订单、收藏、评论、公告资讯、农技学堂、助农脱贫文章等功能；后台提供用户、农户、商品、分类、订单、资讯、评论、轮播图、系统简介等数据维护能力。后端统一提供 REST 接口，前后台 Vue 应用通过接口访问业务数据。

## 主要功能

- 用户管理：普通用户注册登录、个人信息、收货地址、收藏管理。
- 农户管理：农户信息维护、农产品信息管理。
- 商品交易：农产品展示、商品详情、购物车、下单、订单状态管理。
- 内容运营：公告资讯、资讯分类、农技学堂、助农脱贫文章。
- 互动评论：农产品评论、农技学堂评论、助农脱贫评论。
- 后台管理：分类、轮播图、系统简介、关于我们、订单统计等管理功能。
- 文件上传：支持图片、视频、文档等静态资源上传与访问。

## 技术栈

### 后端

- Java 8
- Spring Boot 2.2.2.RELEASE
- MyBatis + MyBatis-Plus
- MySQL 8.x
- Apache Shiro
- Maven

### 前端

- Vue 2
- Vue Router
- Vuex
- Element UI
- Axios
- ECharts
- Vue CLI

## 目录结构

```text
.
├── src/main/java/com              # 后端源码
│   ├── controller                 # 接口控制器
│   ├── service                    # 业务服务
│   ├── dao                        # MyBatis DAO
│   ├── entity                     # 实体、VO、模型
│   ├── config                     # Spring / MyBatis / 支付配置
│   └── utils                      # 工具类
├── src/main/resources
│   ├── mapper                     # MyBatis XML 映射文件
│   ├── static                     # 后端静态资源
│   ├── admin/admin                # 后台管理端 Vue 项目
│   ├── front/front                # 前台用户端 Vue 项目
│   └── application.yml            # 后端配置
├── pom.xml                        # Maven 配置
└── README.md
```

## 环境要求

- JDK 1.8
- Maven 3.6+
- MySQL 8.x
- Node.js 12/14（前端依赖包含 node-sass，建议使用较老 LTS 版本）
- npm 6+

## 后端运行

1. 创建 MySQL 数据库：

```sql
CREATE DATABASE springboot2855f2n2 DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci;
```

2. 修改数据库连接配置：

```yaml
# src/main/resources/application.yml
spring:
  datasource:
    url: jdbc:mysql://127.0.0.1:3306/springboot2855f2n2?useUnicode=true&characterEncoding=utf-8&serverTimezone=GMT%2B8&useSSL=false
    username: root
    password: 123456
```

3. 启动后端服务：

```bash
mvn spring-boot:run
```

后端默认地址：

```text
http://localhost:8080/springboot2855f2n2
```

> 注意：当前仓库未包含数据库初始化 SQL 文件。首次运行前需要准备与实体和 Mapper 对应的数据表，或从原始项目资料中补充数据库脚本。

## 前台运行

```bash
cd src/main/resources/front/front
npm install
npm run serve
```

前台接口地址配置位于：

```text
src/main/resources/front/front/src/config/config.js
```

默认接口地址：

```text
http://localhost:8080/springboot2855f2n2/
```

## 后台运行

```bash
cd src/main/resources/admin/admin
npm install
npm run serve
```

后台管理端主要模块包括：用户、农户、农产品、产品分类、订单、公告资讯、农技学堂、助农脱贫、评论、轮播图、系统简介、关于我们等。

## 打包构建

后端打包：

```bash
mvn clean package
```

前台打包：

```bash
cd src/main/resources/front/front
npm run build
```

后台打包：

```bash
cd src/main/resources/admin/admin
npm run build
```

## 常用接口模块

| 模块 | 接口前缀 | 说明 |
| --- | --- | --- |
| 用户 | `/yonghu` | 用户注册、登录、资料维护 |
| 农户 | `/nonghu` | 农户注册、登录、资料维护 |
| 农产品 | `/zhunongshangpin` | 商品列表、详情、统计 |
| 产品分类 | `/chanpinfenlei` | 商品分类维护 |
| 购物车 | `/cart` | 购物车增删改查 |
| 订单 | `/orders` | 订单管理、统计 |
| 农技学堂 | `/nongjixuetang` | 农技课程/文章维护 |
| 助农脱贫 | `/zhunongtuopin` | 助农文章维护 |
| 公告资讯 | `/news` | 资讯内容维护 |
| 文件 | `/file` | 文件上传下载 |

## 说明

- 项目根目录 `/upload/` 为本地运行时上传目录，已加入 Git 忽略。
- `src/main/resources/static/upload/` 中的图片、视频、文档为项目静态示例资源，会随源码保留。
- 如需部署到服务器，请同步修改前端接口地址和后端数据库连接配置。
