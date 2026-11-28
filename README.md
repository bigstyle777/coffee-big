<div align="center">
  <img src="docs/images/banner.svg" alt="Coffee Big · 拾光咖啡点单系统" width="100%" />
  <br />
  <br />

  <a href="https://github.com/bigstyle777/coffee-big/stargazers"><img src="https://img.shields.io/github/stars/bigstyle777/coffee-big?style=flat-square&color=D5CEA3&labelColor=3C2A21" alt="Stars" /></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-D5CEA3?style=flat-square&labelColor=3C2A21" alt="License" /></a>
  <img src="https://img.shields.io/badge/Java-21-3C2A21?style=flat-square&logo=openjdk&logoColor=white" alt="Java 21" />
  <img src="https://img.shields.io/badge/Spring%20Boot-4.0.8-6DB33F?style=flat-square&logo=springboot&logoColor=white" alt="Spring Boot" />
  <img src="https://img.shields.io/badge/uni--app-Vue%203-2B9939?style=flat-square&logo=vue.js&logoColor=white" alt="uni-app" />
  <img src="https://img.shields.io/badge/MySQL-8.4-4479A1?style=flat-square&logo=mysql&logoColor=white" alt="MySQL" />
  <img src="https://img.shields.io/badge/Redis-7-DC382D?style=flat-square&logo=redis&logoColor=white" alt="Redis" />
  <img src="https://img.shields.io/badge/Docker-Compose-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker" />

  <p>一套真正跑得起来的咖啡店点单系统：顾客小程序 + 店长后台 + Spring Boot 后端。</p>
</div>

---

## 项目简介

**Coffee Big（拾光咖啡）** 是一个前后端分离的咖啡点单全链路项目。它不是只有页面的 UI Demo：从微信登录、菜单与规格、购物袋与优惠券，到下单支付、取餐码、店长接单出杯、商品与活动管理，所有环节都有对应的后端实现、数据库迁移脚本和单元测试。

项目坚持三个朴素的原则：

- **金额只信后端**：前端只提交商品 ID 与规格选项 ID，价格一律由后端查库重算。
- **核心链路不引入 MQ**：下单、扣库存、状态流转都在 `@Transactional` 内同步完成；日志、通知交给虚拟线程异步处理。
- **单工程双角色**：顾客与店长共用一个 uni-app 工程，店长在个人中心激活工作台入口，管理操作走独立的店长后台。

<div align="right"><a href="#目录">回到目录 ↑</a></div>

## 目录

- [功能特性](#功能特性)
- [界面预览](#界面预览)
- [系统架构](#系统架构)
- [技术栈](#技术栈)
- [目录结构](#目录结构)
- [快速开始](#快速开始)
- [数据库迁移](#数据库迁移)
- [构建与测试](#构建与测试)
- [接口速览](#接口速览)
- [上线前检查](#上线前检查)
- [Roadmap](#roadmap)
- [已知限制](#已知限制)
- [License](#license)

## 功能特性

<table>
  <tr>
    <th width="33%">顾客端（uni-app）</th>
    <th width="33%">店长端（Vue 3 后台）</th>
    <th width="34%">工程能力</th>
  </tr>
  <tr>
    <td>
      <ul>
        <li>分类与商品联动滚动</li>
        <li>规格 / 加料多选，实时算价</li>
        <li>购物袋去重与数量管理</li>
        <li>满减、优惠券与取餐方式</li>
        <li>订单列表、详情与取消</li>
        <li>取餐码展示与状态追踪</li>
        <li>限时秒杀与抢购</li>
        <li>菜单离线缓存、断网兜底</li>
      </ul>
    </td>
    <td>
      <ul>
        <li>账号密码登录 + Token 鉴权</li>
        <li>经营看板：营收、订单、热销</li>
        <li>商品 CRUD、库存与上下架</li>
        <li>订单查询、出杯与完成流转</li>
        <li>活动管理：满减 / 秒杀</li>
        <li>秒杀一键预热、开关活动</li>
        <li>商品图片上传</li>
        <li>顾客订单实时刷新</li>
      </ul>
    </td>
    <td>
      <ul>
        <li>服务端重算金额，防篡改</li>
        <li>幂等键 + 条件更新防重复下单</li>
        <li>Redis Lua 原子扣减秒杀库存</li>
        <li>DB 兜底与取消回滚</li>
        <li>Flyway V1–V6 管理表结构</li>
        <li>虚拟线程异步写订单流水</li>
        <li>统一响应 <code>Result&lt;T&gt;</code></li>
        <li>42 个单元测试覆盖核心逻辑</li>
      </ul>
    </td>
  </tr>
</table>

<div align="right"><a href="#目录">回到目录 ↑</a></div>

## 界面预览

**顾客端**（uni-app H5 / 微信小程序）

<table>
  <tr>
    <td align="center"><img src="docs/screenshots/customer-menu.png" width="200" alt="菜单与秒杀" /><br /><sub>菜单 · 分类联动 · 秒杀标记</sub></td>
    <td align="center"><img src="docs/screenshots/customer-spec.png" width="200" alt="规格选择" /><br /><sub>规格 / 加料 · 实时算价</sub></td>
    <td align="center"><img src="docs/screenshots/customer-cart.png" width="200" alt="购物袋" /><br /><sub>购物袋 · 优惠券 · 取餐方式</sub></td>
    <td align="center"><img src="docs/screenshots/customer-order-detail.png" width="200" alt="订单详情" /><br /><sub>取餐码 · 状态追踪</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/screenshots/customer-seckill.png" width="200" alt="限时秒杀" /><br /><sub>限时秒杀</sub></td>
    <td align="center"><img src="docs/screenshots/customer-orders.png" width="200" alt="订单列表" /><br /><sub>订单列表 · 状态筛选</sub></td>
    <td align="center"><img src="docs/screenshots/customer-menu-cart.png" width="200" alt="悬浮购物袋" /><br /><sub>悬浮购物袋 · 快捷结算</sub></td>
    <td align="center"><img src="docs/screenshots/customer-mine.png" width="200" alt="个人中心" /><br /><sub>个人中心 · 店长入口</sub></td>
  </tr>
</table>

**店长后台**（Vue 3 + Element Plus）

<table>
  <tr>
    <td align="center"><img src="docs/screenshots/admin-dashboard.png" width="440" alt="经营看板" /><br /><sub>经营看板 · 今日营收与热销</sub></td>
    <td align="center"><img src="docs/screenshots/admin-orders.png" width="440" alt="订单管理" /><br /><sub>订单管理 · 出杯与完成</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/screenshots/admin-products.png" width="440" alt="商品管理" /><br /><sub>商品管理 · 库存与上下架</sub></td>
    <td align="center"><img src="docs/screenshots/admin-activities.png" width="440" alt="活动管理" /><br /><sub>活动管理 · 秒杀预热与开关</sub></td>
  </tr>
</table>

> 以上截图来自本地真实运行环境（Docker Compose 启动后直接截取），不含任何设计稿或 Mock 页面。

<div align="right"><a href="#目录">回到目录 ↑</a></div>

## 系统架构

<img src="docs/images/architecture.svg" alt="系统架构图" width="100%" />

- **接入层**：顾客端与店长后台分别由 Nginx 托管，`/api` 与 `/uploads` 统一反代到后端，浏览器无跨域。
- **应用层**：Spring Boot 4 单体应用，按认证、菜单商品、订单支付、活动秒杀、后台管理拆分模块。
- **数据层**：MySQL 8.4 存业务数据（Flyway 管理迁移），Redis 7 承担取餐码、幂等键与秒杀库存。
- **异步策略**：订单状态流水通过 `@TransactionalEventListener(AFTER_COMMIT)` + `@Async` 虚拟线程写入，不阻塞主链路。
- **支付抽象**：`PaymentService` 以 Provider 形式切换，当前为仿微信流程的模拟支付，预留微信支付 V3 接入骨架。

<div align="right"><a href="#目录">回到目录 ↑</a></div>

## 技术栈

| 层次 | 技术选型 |
| --- | --- |
| 顾客端 | uni-app · Vue 3 `<script setup>` · TypeScript · Pinia · SCSS（可构建 H5 / 微信小程序 / 支付宝小程序 / App） |
| 店长后台 | Vue 3 · Element Plus · Vite · Vue Router · Axios |
| 后端 | Java 21 · Spring Boot 4.0.8 · MyBatis-Plus 3.5.18 · Flyway · JWT（jjwt 0.12.6） · Hutool |
| 数据 | MySQL 8.4 · Redis 7 |
| 交付 | Docker Compose · 多阶段 Dockerfile · Nginx |
| 质量 | JUnit 5 · Mockito · 42 个单元测试 · TypeScript 类型检查 · 多端构建验证 |

<div align="right"><a href="#目录">回到目录 ↑</a></div>

## 目录结构

```text
coffee-big/
├── backend/                    Spring Boot 后端
│   ├── src/main/java/com/coffee/
│   │   ├── controller/         接口层（顾客端 / 店长端）
│   │   ├── service/            业务逻辑与支付 Provider
│   │   ├── mapper/             MyBatis-Plus Mapper
│   │   └── security/           JWT 与店长 Token 拦截器
│   ├── src/main/resources/db/migration/   Flyway V1–V6
│   └── src/test/               42 个单元测试
├── frontend/                   uni-app 顾客端
│   └── src/pages/              菜单 / 秒杀 / 订单 / 个人中心
├── admin-web/                  Vue 3 店长后台
│   └── src/views/              看板 / 商品 / 订单 / 活动
├── docs/                       README 视觉素材与运行截图
├── docker-compose.yml          MySQL + Redis + 后端 + 两个前端
└── .env.example                环境变量模板
```

<div align="right"><a href="#目录">回到目录 ↑</a></div>

## 快速开始

### 方式一：Docker Compose（推荐）

前置：Docker Desktop 已启动（`docker info` 能返回版本）。

```powershell
# 1. 准备环境变量
Copy-Item .env.example .env

# 2. 打开 .env，至少填写：
#    MYSQL_ROOT_PASSWORD / MYSQL_PASSWORD
#    JWT_SECRET              # 至少 32 位，建议 openssl rand -base64 48
#    ADMIN_PASSWORD          # 店长后台初始密码，留空则不创建后台账号
#    SPRING_PROFILES_ACTIVE=dev     # 启用 H5 体验登录 /api/auth/dev-login
#    PAY_MOCK_ENABLED=true          # 没有微信支付时，必须开启模拟支付

# 3. 启动
docker compose up -d --build
```

启动后：

| 入口 | 地址 | 说明 |
| --- | --- | --- |
| 顾客端 H5 | http://localhost:8081 | 端口由 `.env` 的 `WEB_PORT` 决定 |
| 店长后台 | http://localhost:8082 | 账号见 `ADMIN_USERNAME` / `ADMIN_PASSWORD` |
| 健康检查 | http://localhost:8081/api/health | 返回 database / redis 状态 |

后端 8080 端口只在内网暴露，对外由两个 Nginx 反代 `/api` 与 `/uploads`。

```powershell
docker compose down       # 停止
docker compose down -v    # 连数据卷一起清空
```

### 方式二：本地开发

需要本机已装 JDK 21、Maven 3.9+、Node 20、MySQL 8、Redis 7。

```powershell
# 后端：默认连接 localhost:3306 / localhost:6379（root/root）
$env:JWT_SECRET="换成你自己的至少32位字符串"
mvn -f backend/pom.xml spring-boot:run

# 顾客端 H5（5173，vite 已把 /api 代理到 8080）
cd frontend; npm install; npm run dev:h5

# 店长后台（5174，已代理 /api 与 /uploads）
cd admin-web; npm install; npm run dev
```

数据库连接可用 `MYSQL_URL`、`MYSQL_USERNAME`、`MYSQL_PASSWORD`、`REDIS_HOST`、`REDIS_PORT` 覆盖，见 [application-dev.yml](backend/src/main/resources/application-dev.yml)。

<div align="right"><a href="#目录">回到目录 ↑</a></div>

## 数据库迁移

**表结构只由 Flyway 管理**，脚本位于 [backend/src/main/resources/db/migration](backend/src/main/resources/db/migration)：

| 版本 | 内容 |
| --- | --- |
| V1 | 用户、分类、商品、规格组 / 选项、商品-规格组、订单、订单明细、订单流水 |
| V2 | 菜单种子数据（3 分类 / 6 商品 / 4 规格组） |
| V3 | 商品库存、订单优惠与幂等键、优惠券 |
| V4 | 店长后台账号 `sys_admin` |
| V5 | 营销活动与秒杀（活动、活动商品绑定、订单活动字段） |
| V6 | 支付抽象层（支付渠道、预支付 ID、交易号、退款字段） |

应用启动时自动执行，**不要手工建表**。根目录旧的 `sql/schema.sql` 只覆盖 V1，已删除，结构以 V1–V6 为准。

首次启动且 `sys_admin` 为空时，会用 `ADMIN_PASSWORD` 创建后台账号；账号已存在时不会覆盖密码。

<div align="right"><a href="#目录">回到目录 ↑</a></div>

## 构建与测试

```powershell
# 后端：编译 + 42 个单元测试
mvn -f backend/pom.xml clean verify

# 顾客端 H5 产物：frontend/dist/build/h5
cd frontend; npm run build:h5

# 微信小程序产物：frontend/dist/build/mp-weixin
cd frontend; npm run build:mp-weixin

# 店长后台产物：admin-web/dist
cd admin-web; npm run build
```

单元测试覆盖金额重算、必选 / 单选 / 越界规格校验、下架商品、取餐方式、满减与优惠券、幂等下单、支付与退款、秒杀库存与限购、后台登录与订单流转。

<div align="right"><a href="#目录">回到目录 ↑</a></div>

## 接口速览

**公开接口**

- `POST /api/auth/wx-login` 微信登录
- `POST /api/auth/dev-login` 体验登录（仅 dev profile 注册）
- `GET /api/menu/list` 菜单树
- `GET /api/activity/seckill/list` 秒杀活动列表
- `GET /api/health` 健康检查

**顾客接口**（需 `Authorization: Bearer <token>`）

- `POST /api/order/create`、`GET /api/order/list`、`GET /api/order/{id}`、`POST /api/order/cancel/{id}`
- `POST /api/order/seckill` 秒杀下单
- `POST /api/pay/prepay`、`POST /api/pay/mock/confirm`
- `GET /api/coupon/available`

**店长后台接口**（需 `Authorization: Bearer <admin-token>`，由 `/api/admin/auth/login` 获取）

- `GET /api/admin/order/page`、`PUT /api/admin/order/status`、`POST /api/admin/order/{id}/cancel`
- `GET /api/admin/product/page`、`POST/PUT/DELETE /api/admin/product...`
- `GET /api/admin/activity/page`、`POST /api/admin/activity`、`POST /api/admin/activity/{id}/preheat`、`PUT /api/admin/activity/{id}/open`
- `GET /api/admin/dashboard/summary`

所有接口统一返回 `{ code, message, data }`，`code = 200` 为成功。

<div align="right"><a href="#目录">回到目录 ↑</a></div>

## 上线前检查

| 项 | 值 | 原因 |
| --- | --- | --- |
| `SPRING_PROFILES_ACTIVE` | `prod` | dev 会注册免密的 `/api/auth/dev-login` |
| `PAY_MOCK_ENABLED` | `false` | 模拟支付不能对外 |
| `WX_APP_ID` / `WX_APP_SECRET` | 真实小程序 | 否则微信登录不可用 |
| `ADMIN_PASSWORD` | 强密码 | 后台账号初始密码 |
| `MYSQL_*` / `JWT_SECRET` | 自行生成 | 不要使用示例值 |

<div align="right"><a href="#目录">回到目录 ↑</a></div>

## Roadmap

- [ ] 微信支付 V3 真实接入（JSAPI 下单、回调验签、退款）
- [ ] 顾客订单列表分页与按时间筛选
- [ ] 店长账号密码修改 / 重置
- [ ] 加料销量统计与经营报表导出
- [ ] GitHub Actions：后端测试 + 三端构建流水线

## 已知限制

- **微信支付尚未接入**：`PAY_PROVIDER=wechat` 时 [WechatPaymentService](backend/src/main/java/com/coffee/service/impl/WechatPaymentService.java) 会明确抛“尚未接入”，目前只有模拟支付可走通。
- **后台密码无法通过环境变量修改**：账号已存在时 `ADMIN_PASSWORD` 不生效。忘记密码可删除 `sys_admin` 记录后重启后端重新创建。
- **顾客订单列表未分页**：支持按状态筛选，但固定只返回最近 50 条。
- **秒杀必须先预热再开启活动**：未预热直接开启会提示“请先一键预热”。
- **上传图片存在容器卷**：`coffee-uploads`，换机器需要迁移该卷。

## License

本项目基于 [MIT License](LICENSE) 开源，可自由学习、修改与商用。

<div align="center">
  <sub>Coffee Big · 一杯好咖啡，从一次干净的下单开始</sub>
</div>
