# 尚硅谷公寓租赁平台后端模块

本仓库整理自尚硅谷公寓租赁平台项目，主要保存后端业务模块源码，包含后台管理端 `web-admin` 和移动/用户端 `web-app` 两部分。

项目围绕公寓租赁业务展开，覆盖公寓、房间、租约、看房预约、用户、系统岗位、支付方式、配套设施、标签、属性、杂费、地区等核心业务对象，适合用于学习 Spring Boot 分层开发、MyBatis-Plus 数据访问、RESTful 接口设计和后台管理业务建模。

## 项目说明

当前仓库是课程项目源码的模块整理版，重点保留 Controller、Service、Mapper、Mapper XML、VO 等业务代码。

由于本仓库不包含完整父工程、启动类、公共实体模块、配置文件、数据库脚本和依赖管理文件，因此不能直接作为完整 Spring Boot 应用一键启动。若要运行，需要将这些模块放回完整课程工程，或自行补齐公共依赖、配置和数据库环境。

## 模块结构

```text
.
├── web-admin
│   ├── Controller      # 后台管理端接口
│   ├── Service接口     # 后台业务服务接口
│   ├── Service实现类   # 后台业务服务实现
│   ├── Mapper接口      # 后台 MyBatis-Plus Mapper
│   ├── MapperXml       # 后台 MyBatis XML 映射
│   └── VO              # 后台视图对象 / 请求对象
├── web-app
│   ├── Controller      # 用户端接口
│   ├── Service接口     # 用户端业务服务接口
│   ├── Service实现类   # 用户端业务服务实现
│   ├── Mapper接口      # 用户端 MyBatis-Plus Mapper
│   ├── MapperXml       # 用户端 MyBatis XML 映射
│   └── VO              # 用户端视图对象 / 请求对象
├── .gitignore
└── README.md
```

## 技术栈

- Java
- Spring Boot / Spring MVC
- MyBatis-Plus
- MyBatis XML
- Lombok
- RESTful API
- 分层架构：Controller、Service、Mapper、VO

根据课程完整工程，运行时通常还会配合 MySQL、Redis、对象存储、验证码、登录认证等基础设施；本仓库未提交个人配置和密钥。

## 功能概览

### 后台管理端 `web-admin`

后台管理端面向运营和管理员，主要包含：

- 公寓管理：新增/修改、公寓分页、公寓详情、删除、发布状态维护
- 房间管理：新增/修改、房间分页、房间详情、删除、发布状态维护
- 属性管理：属性 key/value 的维护和查询
- 杂费管理：费用 key/value 的维护和查询
- 配套管理：公寓/房间配套设施维护
- 标签管理：标签列表、新增/修改、删除
- 租期管理：租期列表、新增/修改、删除
- 支付方式管理：支付方式列表、新增/修改、删除
- 地区管理：省、市、区三级地区查询
- 租约管理：租约保存、分页、详情、删除、状态维护
- 看房预约管理：预约分页、预约状态维护
- 登录认证：验证码、登录、当前用户信息
- 系统管理：岗位管理、后台用户管理、用户状态维护
- 用户管理：用户分页、用户状态维护
- 文件上传：图片或资源上传接口

### 用户端 `web-app`

用户端面向租客，主要包含：

- 公寓详情查询
- 房间分页查询、房间详情、公寓下房间查询
- 看房预约提交、列表、详情
- 租约列表、租约详情、租约状态更新、租约提交
- 浏览历史分页
- 租期查询
- 支付方式查询
- 省市区查询
- 短信验证码登录、登录、当前用户信息

## 接口概览

### 后台管理端接口

| 模块 | 基础路径 | 主要接口 |
| --- | --- | --- |
| 登录认证 | `/admin` | `login/captcha`, `login`, `info` |
| 公寓管理 | `/admin/apartment` | `saveOrUpdate`, `pageItem`, `getDetailById`, `removeById`, `updateReleaseStatusById`, `listInfoByDistrictId` |
| 房间管理 | `/admin/room` | `saveOrUpdate`, `pageItem`, `getDetailById`, `removeById`, `updateReleaseStatusById`, `listBasicByApartmentId` |
| 属性管理 | `/admin/attr` | `key/saveOrUpdate`, `value/saveOrUpdate`, `list`, `key/deleteById`, `value/deleteById` |
| 杂费管理 | `/admin/fee` | `key/saveOrUpdate`, `value/saveOrUpdate`, `list`, `key/deleteById`, `value/deleteById` |
| 配套管理 | `/admin/facility` | `list`, `saveOrUpdate`, `deleteById` |
| 标签管理 | `/admin/label` | `list`, `saveOrUpdate`, `deleteById` |
| 租期管理 | `/admin/term` | `list`, `saveOrUpdate`, `deleteById` |
| 支付方式 | `/admin/payment` | `list`, `saveOrUpdate`, `deleteById` |
| 地区管理 | `/admin/region` | `province/list`, `city/listByProvinceId`, `district/listByCityId` |
| 租约管理 | `/admin/agreement` | `saveOrUpdate`, `page`, `getById`, `removeById`, `updateStatusById` |
| 看房预约 | `/admin/appointment` | `page`, `updateStatusById` |
| 岗位管理 | `/admin/system/post` | `page`, `saveOrUpdate`, `deleteById`, `getById`, `list`, `updateStatusByPostId` |
| 后台用户 | `/admin/system/user` | `page`, `getById`, `saveOrUpdate`, `isUserNameAvailable`, `deleteById`, `updateStatusByUserId` |
| 用户管理 | `/admin/user` | `page`, `updateStatusById` |
| 文件上传 | `/admin/file` | `upload` |

### 用户端接口

| 模块 | 基础路径 | 主要接口 |
| --- | --- | --- |
| 登录认证 | `/app` | `login/getCode`, `login`, `info` |
| 公寓 | `/app/apartment` | `getDetailById` |
| 房间 | `/app/room` | `pageItem`, `getDetailById`, `pageItemByApartmentId` |
| 看房预约 | `/app/appointment` | `saveOrUpdate`, `listItem`, `getDetailById` |
| 租约 | `/app/agreement` | `listItem`, `getDetailById`, `updateStatusById`, `saveOrUpdate` |
| 浏览历史 | `/app/history` | `pageItem` |
| 租期 | `/app/term` | `listByRoomId` |
| 支付方式 | `/app/payment` | `listByRoomId`, `list` |
| 地区 | `/app/region` | `province/list`, `city/listByProvinceId`, `district/listByCityId` |

## 运行准备

如果要将本仓库代码接入完整项目，需要补齐以下内容：

1. 父工程或完整 Maven/Gradle 依赖管理
2. Spring Boot 启动类
3. 公共模块，例如实体类、枚举、通用返回对象、分页对象、工具类等
4. 数据库脚本和 MySQL 连接配置
5. Redis、文件存储、短信服务、验证码、认证授权等外部服务配置
6. `application.yml` 或 `application-*.yml` 环境配置

建议将真实密钥放在环境变量或本地私有配置文件中，不要提交到 Git 仓库。

## 本地配置示例

下面仅为示例，具体配置请以完整课程工程为准：

```yaml
spring:
  datasource:
    url: jdbc:mysql://localhost:3306/lease?useUnicode=true&characterEncoding=utf-8&serverTimezone=Asia/Shanghai
    username: your_username
    password: your_password
  data:
    redis:
      host: localhost
      port: 6379

mybatis-plus:
  mapper-locations: classpath*:mapper/**/*.xml
```

请不要把包含真实账号、密码、AccessKey、Token 的配置文件提交到仓库。

## 安全与隐私

本仓库已通过 `.gitignore` 排除以下内容：

- `.env`、本地配置、密钥文件
- IDE 配置文件
- `node_modules` 和本地工具文件
- 编译产物、日志、临时文件
- 复制产生的 `(1)` 副本文件

提交前也对暂存内容进行了敏感词检查，未发现明文个人 key、token 或云服务密钥。

## 学习重点

这个项目适合重点关注：

- 后台管理端与用户端接口拆分
- Controller、Service、Mapper 的职责划分
- VO 对象在请求和响应中的使用
- MyBatis-Plus 基础 CRUD 与 XML 自定义查询结合
- 房源、公寓、租约、预约等租赁业务模型设计
- 登录、验证码、用户状态、发布状态等常见业务流程

## 免责声明

本仓库仅用于个人学习和课程项目整理，参考尚硅谷公寓租赁平台项目。若用于生产环境，请补齐完整工程结构、配置管理、安全校验、权限控制、异常处理、日志审计和测试用例。
