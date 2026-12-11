# mall-swarm

> mall 电商微服务源码研读：下单链路、ES 搜索、消息队列

上游开源项目 [mall-swarm](https://github.com/macrozheng/mall-swarm) 的完整源码副本（浅克隆、已去 `.git`），供阅读与二次开发练习。保留原 LICENSE，版权归上游作者。

## 版本

| 部分 | 锁定提交 | 技术栈 |
|---|---|---|
| `mall-swarm/` | `04c442fe` | Spring Boot 3.5.14 / Spring Cloud 2025.0.2 / Sa-Token / Elasticsearch + RabbitMQ + MongoDB + MinIO |
| `ui/mall-admin-web/` | `81fc17e5` | Vue3 |

## 目录

```
mall-swarm/   后端多模块工程
ui/mall-admin-web/  前端工程
docs/三个项目详解.md   功能拆解 / 实现原理 / 面试讲法 / 4 周计划（同时覆盖另外两个项目）
```

## 模块

mall-gateway   网关（8201）
mall-auth      认证（8401，Sa-Token）
mall-admin     后台管理（8080）
mall-portal    前台商城（8085）
mall-search    商品搜索（8081，Elasticsearch）
mall-monitor   监控（8101）
mall-common / mall-mbg / mall-demo  公共 / 代码生成 / 示例

## 启动

1. 起依赖：MySQL、Redis、MongoDB、Elasticsearch、RabbitMQ、MinIO（`document/` 有部署说明）
2. 导入 `document/sql/mall.sql`，启动 `mall-admin` 与 `mall-portal`
3. `cd ui/mall-admin-web && npm install && npm run dev`，默认 8080

## 值得抄进简历的四个点

- 下单链路：校验库存 → 生成订单 → 扣减库存 → 清购物车 → 发延迟消息，是完整的分布式事务教学
- 关单：RabbitMQ 延迟队列（TTL + 死信交换机），超时未支付自动取消并回滚库存
- 搜索：商品同步到 ES，`ProductEsDao` 做关键词 + 分类 + 品牌聚合
- 权限：Sa-Token 的 `@SaCheckLogin` / `@SaCheckPermission`，比 Shiro 更轻
