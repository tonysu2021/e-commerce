# E-Commerce 電商平台

企業級微服務電商系統，採用反應式架構與事件驅動設計，支援雲原生部署。

## 專案簡介

這是一個基於微服務架構的電子商務平台，專注於以下特點：

- **反應式架構**：採用 Spring WebFlux + Project Reactor 實現非阻塞 I/O
- **事件驅動**：使用 RabbitMQ 實現服務間異步通訊
- **服務網格**：整合 Istio + Envoy 進行服務註冊與請求路由
- **雲原生**：支援 Kubernetes 容器化部署
- **高可擴展性**：Snowflake 分散式 ID 生成，支援水平擴展

## 成員

Tony.su

## 目錄

- [系統架構](#系統架構)
- [技術棧](#技術棧)
- [專案結構](#專案結構)
- [環境需求](#環境需求)
- [快速開始](#快速開始)
- [服務說明](#服務說明)
- [資料庫設計](#資料庫設計)
- [API 端點](#api-端點)
- [部署指南](#部署指南)
- [架構特點](#架構特點)

## 系統架構

```
┌─────────────────┐
│  React Frontend │
└────────┬────────┘
         │
         ▼
┌─────────────────────────────────────────────┐
│        commerce-client (API Gateway)        │
│              Port: 10078                    │
│     Authentication & Request Aggregation    │
└──────┬──────────────────────────────┬───────┘
       │                              │
       ▼                              ▼
┌─────────────────┐          ┌─────────────────┐
│ commerce-biz-   │          │ commerce-biz-   │
│   customer      │◄────────►│    order        │
│  Port: 10079    │          │  Port: 10080    │
└────────┬────────┘          └────────┬────────┘
         │                            │
         │    ┌─────────────────┐    │
         ├───►│ commerce-biz-   │◄───┤
         │    │   product       │    │
         │    │  Port: 10081    │    │
         │    └─────────────────┘    │
         │                            │
         ▼                            ▼
┌──────────────────────────────────────────────┐
│       commerce-trading-center                │
│        Transaction Coordination              │
└──────────────────────────────────────────────┘
         │
         ▼
┌──────────────────────────────────────────────┐
│            Infrastructure Layer              │
│  PostgreSQL │ RabbitMQ │ Redis │ HAProxy     │
└──────────────────────────────────────────────┘
```

## 技術棧

### 後端

| 技術 | 版本 | 用途 |
|------|------|------|
| Java | 13 | 核心語言 |
| Spring Boot | 2.4.2 | 應用框架 |
| Spring WebFlux | 2.4.2 | 反應式 Web 框架 |
| Project Reactor | 3.4.x | 反應式編程 (Mono/Flux) |
| R2DBC PostgreSQL | 0.8.x | 反應式資料庫驅動 |
| Spring Cloud Stream | 3.1.x | 消息抽象層 |
| Reactive Feign | 3.x | 服務間反應式通訊 |
| Maven | 3.6.3 | 建置工具 |
| Gradle | 6.4 | 建置工具（輔助） |
| Flyway | 7.x | 資料庫版本管理 |

### 前端

| 技術 | 版本 | 用途 |
|------|------|------|
| React | 16.12 | UI 框架 |
| Redux | 4.x | 狀態管理 |
| Redux Thunk | 2.x | 異步 Action |
| React Router DOM | 5.x | 路由管理 |
| Axios | 0.21.x | HTTP 客戶端 |
| Webpack | 4.x | 模組打包 |
| Babel | 7.x | JavaScript 編譯器 |

### 基礎設施

| 技術 | 用途 |
|------|------|
| PostgreSQL | 主要資料庫 |
| RabbitMQ | 消息佇列 |
| Redis | 分散式快取 |
| Kubernetes | 容器編排 |
| Istio | 服務網格 |
| Envoy | 服務代理 |
| HAProxy | 負載均衡器 |
| Docker | 容器化 |

## 專案結構

### 業務模組

| 模組 | 端口 | 職責 | 狀態 |
|------|------|------|------|
| **commerce-client** | 10078 | API 閘道，統一入口，認證授權 | ✅ 運行中 |
| **commerce-biz-customer** | 10079 | 消費者管理、客戶資料 | ✅ 運行中 |
| **commerce-biz-product** | 10081 | 商品、庫存、供應商管理 | ✅ 運行中 |
| **commerce-biz-order** | 10080 | 訂單處理、訂單明細 | ✅ 運行中 |
| **commerce-biz-payment** | - | 金流、信用卡、發票 | ⏸️ 尚未開發 |
| **commerce-trading-center** | - | 跨域交易協調、最終決策 | ✅ 運行中 |

### 整合模組

| 模組 | 職責 |
|------|------|
| **commerce-web** | Reactor、Web 常用功能、協議介面、例外處理 |
| **commerce-reactor** | EventBus、事件處理器、發布訂閱模式 |
| **commerce-stream** | 消息串流處理 |
| **commerce-cache** | 快取抽象層 |
| **auth-common** | 認證授權共用模組 |

### 前端模組

| 模組 | 職責 |
|------|------|
| **commerce-front-react** | React 前端應用 |

### 部署模組

| 模組 | 職責 |
|------|------|
| **commerce-deploy/commerce-postgres** | PostgreSQL 容器配置 |
| **commerce-deploy/commerce-rabbit** | RabbitMQ 容器配置 |
| **commerce-deploy/commerce-redis** | Redis 容器配置 |
| **commerce-deploy/commerce-haproxy** | HAProxy 負載均衡配置 |

## 環境需求

### 開發環境

- **JDK**: 13+ (推薦 jdk-13.0.2)
- **Maven**: 3.6.3+
- **Gradle**: 6.4+
- **Node.js**: 12+
- **Docker**: 19.03+
- **PostgreSQL Client**: psql (選用)

### Host 設定

在本地開發環境中，需在 `/etc/hosts` (Linux/Mac) 或 `C:\Windows\System32\drivers\etc\hosts` (Windows) 添加以下配置：

```text
# E-commerce Services
172.20.111.189 commerce-postgres
172.20.111.189 commerce-rabbit
172.20.111.189 commerce-redis
127.0.0.1 commerce-biz-customer
```

## 快速開始

### 1. 部署共用組件到本機 .m2

Windows 預設路徑：`C:\Users\User\.m2\repository`

```bash
# 必須先將共用組件 commerce-web 部署至 .m2
mvn clean package deploy -Dmaven.test.skip=true
```

### 2. 啟動基礎設施服務

```bash
# 啟動 PostgreSQL
cd commerce-deploy/commerce-postgres
docker-compose up -d

# 啟動 RabbitMQ
cd ../commerce-rabbit
docker-compose up -d

# 啟動 Redis
cd ../commerce-redis
docker-compose up -d
```

### 3. 建置並啟動業務服務

```bash
# 建置所有服務
mvn clean package -Dmaven.test.skip=true

# 啟動各服務（每個服務在獨立終端）
cd commerce-biz-customer && mvn spring-boot:run
cd commerce-biz-product && mvn spring-boot:run
cd commerce-biz-order && mvn spring-boot:run
cd commerce-client && mvn spring-boot:run
```

### 4. 啟動前端應用

```bash
cd commerce-front-react
npm install
npm start
```

前端將在 `http://localhost:3000` 啟動。

## 服務說明

### Commerce Client (API Gateway)

**端口**: 10078
**職責**:
- 統一入口，聚合後端服務
- JWT 認證與授權
- 請求路由與轉發
- 即時事件推送 (Server-Sent Events)

**關鍵端點**:
- `POST /commerce-client/auth/login` - 用戶登入
- `POST /commerce-client/auth/refreshToken` - 刷新 Token
- `DELETE /commerce-client/auth/logout` - 用戶登出
- `GET /commerce-client/customer/events/{rate}` - SSE 事件串流

### Commerce Biz Customer

**端口**: 10079
**職責**:
- 客戶資料管理
- 用戶註冊與身份驗證
- 客戶資訊 CRUD

**技術特點**:
- Redis 快取優化
- 資料異動發布事件至 RabbitMQ
- @EventHandler 監聽外部指令

### Commerce Biz Product

**端口**: 10081
**職責**:
- 商品目錄管理
- 庫存追蹤
- 供應商管理

**核心實體**:
- Product (商品)
- Inventory (庫存)
- Supplier (供應商)
- Category (分類)

### Commerce Biz Order

**端口**: 10080
**職責**:
- 訂單建立與處理
- 訂單狀態管理
- 訂單明細關聯

**訊息處理**:
- 支援優先級訂單佇列
- 訂單事件回覆機制

### Commerce Trading Center

**職責**:
- 跨服務交易協調
- Saga 模式編排
- 確保最終一致性

## 資料庫設計

### Schema: `cloud`

#### 核心資料表

**customer** (客戶)
```sql
customer_id       BIGINT PRIMARY KEY
name              VARCHAR(100)
email             VARCHAR(100) UNIQUE
password          VARCHAR(255)
enabled           BOOLEAN
create_time       TIMESTAMP
modify_time       TIMESTAMP
create_by         BIGINT
modify_by         BIGINT
from_ip           VARCHAR(50)
```

**product** (商品)
```sql
product_id        BIGINT PRIMARY KEY
category_id       BIGINT
supplier_id       BIGINT
name              VARCHAR(200)
description       TEXT
price             DECIMAL(10,2)
create_time       TIMESTAMP
modify_time       TIMESTAMP
```

**order** (訂單)
```sql
order_id          BIGINT PRIMARY KEY
customer_id       BIGINT FK -> customer
shipping_id       BIGINT FK -> shipping
payment_id        BIGINT FK -> payment
status            VARCHAR(50)
total_amount      DECIMAL(10,2)
create_time       TIMESTAMP
```

**order_item** (訂單明細)
```sql
order_id          BIGINT FK -> order
product_detail_id BIGINT FK -> product
quantity          INTEGER
price             DECIMAL(10,2)
```

**inventory** (庫存)
```sql
inventory_id      BIGINT PRIMARY KEY
product_id        BIGINT FK -> product
warehouse_id      BIGINT
quantity          INTEGER
```

其他表：`supplier`, `shipping`, `payment`, `credit_card`, `invoice`

### 資料庫遷移

使用 Flyway 進行 Schema 版本控制：
- 遷移腳本位於 `src/main/resources/db/migration/`
- 命名規則：`V{version}__{description}.sql`

## API 端點

### 認證相關

```
POST   /commerce-client/auth/login
POST   /commerce-client/auth/refreshToken
DELETE /commerce-client/auth/logout
```

### 客戶管理

```
GET    /commerce-client/customer/{customerId}
GET    /commerce-client/customer
POST   /commerce-client/customer
PUT    /commerce-client/customer/{customerId}
DELETE /commerce-client/customer/{customerId}
```

### 即時事件 (SSE)

```
GET    /commerce-client/customer/events/{rate}
GET    /commerce-client/customer/apiEvents/{rate}
```

### 消息測試

```
POST   /commerce-client/customer/{type}
```

## 部署指南

### Docker 建置

```bash
# 建置服務映像檔
cd commerce-biz-customer
docker build -t commerce-biz-customer:latest .

# 其他服務類似...
```

### Kubernetes 部署

```bash
# 應用 Deployment 和 Service
kubectl apply -f commerce-deploy/k8s/

# 檢查 Pod 狀態
kubectl get pods -n e-commerce

# 檢查 Service
kubectl get svc -n e-commerce
```

### Istio 設定

```bash
# 安裝 Istio
istioctl install --set profile=demo

# 注入 Envoy Sidecar
kubectl label namespace e-commerce istio-injection=enabled

# 應用 VirtualService 和 DestinationRule
kubectl apply -f commerce-deploy/istio/
```

## 架構特點

### 1. 反應式架構

- **非阻塞 I/O**: 使用 Reactor 的 Mono 和 Flux
- **背壓支援**: 流量控制避免系統過載
- **資源效率**: 少量執行緒處理大量並發請求

```java
// 範例：反應式 Repository
public interface CustomerRepository extends ReactiveCrudRepository<Customer, Long> {
    Mono<Customer> findByEmail(String email);
    Flux<Customer> findByEnabled(Boolean enabled);
}
```

### 2. 事件驅動設計

- **解耦服務**: 透過事件而非直接呼叫通訊
- **異步處理**: RabbitMQ 處理耗時操作
- **事件溯源**: EventBus 支援事件回放

```java
// 範例：發布事件
@Autowired
private StreamBridge streamBridge;

public void publishCustomerEvent(Customer customer) {
    streamBridge.send("customer-out-0", customer);
}
```

### 3. Snowflake 分散式 ID

**結構** (64 bits):
- 1 bit: 符號位（固定為0）
- 41 bits: 時間戳（毫秒級）
- 5 bits: 資料中心 ID
- 5 bits: 工作節點 ID
- 12 bits: 序列號

**特點**:
- 時間有序
- 全局唯一
- 高性能（本地生成）
- 支援分散式環境

### 4. 服務網格 (Istio)

- **服務發現**: 自動註冊與發現
- **流量管理**: 金絲雀發布、A/B 測試
- **可觀測性**: 分散式追蹤、指標收集
- **安全性**: mTLS 服務間加密

### 5. API 閘道模式

- **統一入口**: 單一 API 端點
- **請求聚合**: 減少前端請求次數
- **認證集中**: JWT Token 驗證
- **協議轉換**: HTTP 到 gRPC 等

### 6. 快取策略

- **分散式快取**: Redis 跨服務共享
- **快取失效**: 資料異動自動清除
- **快取預熱**: 應用啟動時載入熱點資料

### 7. 錯誤處理

- **全局例外處理**: @RestControllerAdvice
- **自訂例外**: ResponseStatusCodeException
- **優雅降級**: Reactive Feign 熔斷機制

### 8. 即時通訊

- **Server-Sent Events**: 伺服器推送事件
- **WebSocket 準備**: 雙向通訊支援（預留）

## 設計模式

### 分層架構 (Layered Architecture)

```
Controller Layer    -> 處理 HTTP 請求
Service Layer       -> 業務邏輯、快取、事件發布
Repository Layer    -> 資料存取
```

### 協議介面模式 (Protocol Interface)

- 定義服務契約為介面
- 不同服務實作相同介面
- 支援契約優先開發

### 雙向生產消費者模式

- **Producer**: 發布領域事件至 RabbitMQ
- **Consumer**: 監聽外部指令

### 模板繼承

- 使用 PostgreSQL `LIKE` 繼承基礎表結構
- `basic_table` 包含審計欄位（create_time, modify_by 等）

## 開發注意事項

### 1. 建置順序

必須先建置並部署共用模組：
```bash
cd commerce-web
mvn clean install deploy
```

### 2. 資料庫初始化

首次啟動時 Flyway 會自動執行 Schema 遷移。

### 3. 配置檔案

- `application.yml`: 預設配置
- `application-local.yml`: 本地開發
- `application-dev.yml`: 開發環境

### 4. 測試

目前測試覆蓋率較低，建議添加：
- 單元測試（JUnit 5）
- 整合測試（@SpringBootTest）
- API 測試（WebTestClient）

### 5. 日誌

使用 SLF4J + Logback:
```yaml
logging:
  level:
    root: INFO
    com.ecommerce: DEBUG
```

## 監控與維運

### 健康檢查

```bash
# Spring Boot Actuator
curl http://localhost:10078/actuator/health
```

### 指標收集

- Prometheus: 時序資料庫
- Grafana: 視覺化儀表板

### 分散式追蹤

- Jaeger/Zipkin: 追蹤請求流
- X-Message-ID: 訊息追蹤標頭

## 未來規劃

- [ ] 完成 commerce-biz-payment 模組開發
- [ ] 增加單元測試與整合測試覆蓋率
- [ ] API 文件自動生成（Swagger/OpenAPI）
- [ ] 實作 GraphQL API
- [ ] 加入分散式鎖（Redisson）
- [ ] 實作限流與熔斷機制
- [ ] 完整的可觀測性方案（ELK Stack）
- [ ] CI/CD Pipeline（Jenkins/GitLab CI）

## 常見問題

**Q: 為什麼選擇反應式架構？**
A: 反應式架構在高並發場景下能以較少資源處理更多請求，適合電商平台的流量特性。

**Q: 如何處理分散式交易？**
A: 採用 Saga 模式，透過 commerce-trading-center 協調，確保最終一致性。

**Q: 服務間如何通訊？**
A: 同步使用 Reactive Feign (REST)，異步使用 RabbitMQ。

**Q: 如何保證訊息不重複處理？**
A: 使用 Snowflake ID 和訊息追蹤機制實現冪等性。

## 授權

本專案僅供學習與研究使用。

## 聯絡方式

如有問題或建議，請聯繫：Tony.su

---

**最後更新**: 2025-10-22
**版本**: 1.0.0
