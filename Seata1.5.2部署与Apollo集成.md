# Seata 1.5.2 部署与 Apollo 集成（Windows）

本文档记录 seatademo 工程中 seata-server 的部署步骤，以及客户端 product-server 通过 Apollo 读取 Seata 配置的方法。

## 1. 环境与组件

版本：

- JDK 11（本机路径 `D:\Java\jdk-11.0.13`）
- MySQL 5.7 / 8.0
- Apollo 2.2.0
- Seata 1.5.2
- Spring Boot 2.3.12.RELEASE、Spring Cloud Hoxton.SR12、Spring Cloud Alibaba 2.2.9.RELEASE（引入 seata-spring-boot-starter 1.5.2）
- apollo-client 2.2.0

端口：

- MySQL：3306
- Apollo configservice（含 Eureka meta）：8080
- Apollo adminservice：8090
- Apollo portal：8070
- eureka-server（本工程）：10086
- seata-server：8091（服务端口）、7091（控制台）
- product-server：8523

启动顺序：MySQL → Apollo（configservice → adminservice → portal）→ eureka-server → seata-server → product-server。

## 2. 部署 Apollo 2.2.0

1. 从 https://github.com/apolloconfig/apollo/releases/tag/v2.2.0 下载 `apollo-configservice-2.2.0-github.zip`、`apollo-adminservice-2.2.0-github.zip`、`apollo-portal-2.2.0-github.zip`，分别解压到 `D:\apollo\configservice`、`D:\apollo\adminservice`、`D:\apollo\portal`。
2. 从源码 v2.2.0 的 `scripts/sql/` 获取 `apolloconfigdb.sql`、`apolloportaldb.sql`，导入 MySQL：
   ```bat
   mysql -uroot -p < apolloconfigdb.sql
   mysql -uroot -p < apolloportaldb.sql
   ```
3. 修改数据库连接：
   - `configservice\config\application-github.properties`、`adminservice\config\application-github.properties` 连接 `ApolloConfigDB`
   - `portal\config\application-github.properties` 连接 `ApolloPortalDB`
   ```properties
   spring.datasource.url = jdbc:mysql://localhost:3306/ApolloConfigDB?characterEncoding=utf8&useSSL=false&serverTimezone=Asia/Shanghai
   spring.datasource.username = root
   spring.datasource.password = root
   ```
4. 修改 `portal\config\apollo-env.properties`：
   ```properties
   dev.meta=http://localhost:8080
   ```
5. 依次启动（每个服务一个 cmd 窗口，先 cd 到解压目录）：
   ```bat
   cd /d D:\apollo\configservice
   java -Xms256m -Xmx256m -Dspring.profiles.active=github -Dserver.port=8080 -jar apollo-configservice-2.2.0.jar

   cd /d D:\apollo\adminservice
   java -Xms256m -Xmx256m -Dspring.profiles.active=github -Dserver.port=8090 -jar apollo-adminservice-2.2.0.jar

   cd /d D:\apollo\portal
   java -Xms256m -Xmx256m -Dspring.profiles.active=github,auth -Dserver.port=8070 -jar apollo-portal-2.2.0.jar
   ```
6. 验证：http://localhost:8080 能看到 `APOLLO-CONFIGSERVICE`、`APOLLO-ADMINSERVICE`；http://localhost:8070 用 `apollo / admin` 登录。

## 3. 在 Apollo 中配置 seata-server

1. 在 Portal 创建应用，AppId 为 `seata-server`。
2. 修改 `相关配置/config.txt` 中的数据库连接（`store.db.url`、`store.db.user`、`store.db.password`），确保与本地 MySQL 一致。
3. 把 `config.txt` 导入 `seata-server` 的 `application` namespace，二选一：
   - Portal 文本模式：进入 `application` namespace，点"文本"，粘贴 `config.txt` 内容，保存后点**发布**。
   - 脚本导入：使用 Seata 源码 `script/config-center/apollo/apollo-config.sh`，在 Git Bash 中执行 `相关配置/上传apollo命令.txt` 中的命令。执行前需要在 Portal"管理员工具 → 开放平台授权管理"中创建 token，并授权 `seata-server` 的 `application` namespace。
4. 验证已发布：
   ```bat
   curl http://localhost:8080/configs/seata-server/default/application
   ```

## 4. 部署 seata-server 1.5.2

1. 从 https://github.com/apache/incubator-seata/releases/tag/v1.5.2 下载 `seata-server-1.5.2.zip`，解压到 `D:\seata`。
2. 建库并导入表结构（`global_table`、`branch_table`、`lock_table`、`distributed_lock`）：
   ```sql
   CREATE DATABASE seata DEFAULT CHARSET utf8mb4;
   ```
   然后执行 `script\server\db\mysql.sql`（解压包中没有时，从源码 v1.5.2 同路径获取）。
3. 用 `相关配置/application.yml` 覆盖 `D:\seata\conf\application.yml`。该配置从 Apollo 的 `seata-server` 应用读取配置，并注册到 Eureka `http://localhost:10086/eureka`，应用名为 `default`。
4. **用 JDK 8 或 11 启动**。`seata-server.bat` 中写死了 CMS 垃圾回收参数，JDK 14 及以上会报 `Unrecognized VM option 'CMSParallelRemarkEnabled'`。脚本会优先使用 `JAVACMD` 环境变量：
   ```bat
   set JAVACMD="D:\Java\jdk-11.0.13\bin\java.exe"
   cd /d D:\seata\bin
   seata-server.bat -p 8091 -h 127.0.0.1
   ```
5. 验证：
   - http://localhost:10086 能看到 `DEFAULT` 实例
   - http://localhost:7091 控制台，账号 `seata / seata`

## 5. 配置客户端 product-server

### 5.1 客户端配置说明

`product-server/src/main/resources/application.yml` 中与 Apollo、Seata 相关的配置：

```yaml
app:
  id: ${spring.application.name}   # 即 product-server
apollo:
  meta: http://localhost:8080
  config-service: http://localhost:8080
  bootstrap:
    enabled: true
    namespaces: application

seata:
  enabled: true
  application-id: ${spring.application.name}
  tx-service-group: default_tx_group
  config:
    type: apollo
    apollo:
      apollo-meta: http://localhost:8080
      apollo-config-service: http://localhost:8080
      app-id: seata-server          # 不会生效，见 5.2
      namespace: application
      cluster: default
  registry:
    type: eureka
    eureka:
      weight: 1
      application: default          # 与 seata-server 注册到 Eureka 的名字一致
      service-url: http://localhost:10086/eureka/
```

### 5.2 为什么 yml 中的 vgroup-mapping 不生效

即使 yml 中配置了：

```yaml
seata:
  service:
    vgroup-mapping:
      default_tx_group: default
```

启动时仍然报错：

```
can not get cluster name in registry config 'service.vgroupMapping.default_tx_group', please make sure registry config correct
```

原因有两个：

1. **Seata 1.5.2 在 `config.type` 不是 `file` 时，不读取 yml 中的 `seata.service.*`、`seata.client.*` 等配置。**
   `ConfigurationFactory.buildConfiguration()` 只在 file 模式下用 `SpringBootConfigurationProvider` 包装配置对象。apollo 模式下返回的是原始的 `ApolloConfiguration`，只按以下顺序查找：
   - JVM 系统属性（`-Dxxx`）
   - Apollo

   yml 中只有 `seata.config.*`、`seata.registry.*` 会生效。
2. **Seata 实际读取的 Apollo 应用是 `product-server`，不是 `seata-server`。**
   工程配置了 `app.id=product-server` 和 `apollo.bootstrap.enabled=true`，Apollo 在启动早期就把 `app.id` 写入了系统属性。Seata 的 `ApolloConfiguration.readyApolloConfig()` 只在系统属性中没有 `app.id` 时才设置，所以 `seata.config.apollo.app-id: seata-server` 被跳过。同一个 JVM 中 Apollo 客户端只能有一个 appId。启动日志可以确认：
   ```
   App ID is set to product-server by app.id property from System Property
   ```

因此，客户端需要的 Seata 配置必须放在 Apollo 的 `product-server` 应用中，或者通过 JVM 系统属性传入。下面两种方式都已验证可用。

### 5.3 方式一：在 Apollo 的 product-server 应用中配置（推荐）

1. 在 Portal 创建应用，AppId 为 `product-server`。
2. 在 `application` namespace 中添加以下配置并**发布**：
   ```properties
   service.vgroupMapping.default_tx_group=default
   ```
   `TestController` 中使用了 `@Value("${aaa}")`，需要同时配置 `aaa`，否则启动报错。

   `transport.*`、`client.*` 等配置有默认值，按需从 `config.txt` 中复制。
3. 验证已发布：
   ```bat
   curl http://localhost:8080/configs/product-server/default/application
   ```

多个微服务共用 Seata 配置时，可以在 `seata-server` 应用下创建 public 类型的 namespace（如 `seata-client`）存放客户端配置，在各业务应用中"关联公共 Namespace"，再把客户端的 `seata.config.apollo.namespace` 改为 `seata-client`。

### 5.4 方式二：通过 JVM 启动参数配置

在 product-server 的启动参数（IDEA Run Configuration 的 VM options，或 `java -jar` 命令）中添加：

```
-Dservice.vgroupMapping.default_tx_group=default
```

这种方式不依赖 Apollo 中的配置，适合本地临时验证。配置项多了以后不方便维护，生产环境建议使用方式一。

## 6. 验证

启动 product-server 后，日志中出现以下内容即表示已连上 TC：

```
register TM success. client version:1.5.2, server version:1.5.2 ... R:/x.x.x.x:8091
```

当前 product-server 没有配置数据源，所以只有 TM 注册，没有 RM 注册，属于正常现象。

## 7. 后续：跑通分布式事务还需要的工作

- 为业务服务添加数据源和 MySQL 驱动依赖，并在业务库中执行 Seata 源码 `script/client/at/db/mysql.sql` 创建 `undo_log` 表（AT 模式）。
- 至少再增加一个服务，通过 Feign 调用，在发起方方法上添加 `@GlobalTransactional`，验证全局回滚。

## 8. 常见问题

- **`Unrecognized VM option 'CMSParallelRemarkEnabled'`**：seata-server 使用了 JDK 14 及以上版本启动。设置 `JAVACMD` 指向 JDK 8 或 11，见第 4 节。
- **`can not get cluster name in registry config 'service.vgroupMapping.default_tx_group'`**：客户端在 Apollo 的业务应用中没有读到该配置，按 5.3 或 5.4 处理。
- **客户端连到错误的 IP**：机器有多块网卡（VMware、Docker 虚拟网卡等）时，Eureka 中注册的 IP 可能不可达。检查 http://localhost:10086 中 `DEFAULT` 实例的 IP，必要时禁用多余网卡，或为 seata-server 指定 `-h` 参数。
