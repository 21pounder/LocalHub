# DPTD

[中文说明](README.md)

DPTD is a Spring Boot backend for a local business discovery platform similar
to Dianping. Users can find nearby shops, share reviews, follow other users,
and claim limited-quantity vouchers.

## Features

- **Shop lookups** check the JVM's Caffeine cache first, then Redis, with
  MySQL as the backing store. An optional Nginx (OpenResty) layer can cache
  responses before requests reach the application.
- **Cache invalidation** uses `CanalClientSimulation` to demonstrate how a
  database change event from Canal can trigger cache updates.
- **Phone login** uses verification codes and stores sessions in Redis so
  multiple application instances can share them.
- **Voucher flash sales** use a Redis Lua script to check stock, reserve a
  voucher, and reject duplicate purchases atomically. RabbitMQ delivers
  orders to a background consumer for processing.
- **Social features** include review posts, likes ranked with Redis sorted
  sets, and a feed of posts from followed users.
- **Location and activity tracking** use Redis GEO for nearby shops, bitmaps
  for daily check-ins, and HyperLogLog for approximate unique visitor counts.

## Quick start

Use JDK 8, Maven 3.6+, MySQL 8, and Redis 5.0+. Start RabbitMQ for the
voucher order listeners. Nginx and Canal are optional for experimenting
with proxy caching and database change events.

### 1. Clone the repository

```bash
git clone https://github.com/21pounder/LocalHub.git
cd LocalHub
```

### 2. Initialize MySQL

Create the database named in [application.yaml](src/main/resources/application.yaml)
and load the sample data. Run these commands in the MySQL client from the
repository root.

```sql
CREATE DATABASE IF NOT EXISTS dingping CHARACTER SET utf8mb4;
USE dingping;
SOURCE src/main/resources/db/hmdp.sql;
```

### 3. Configure local services

Check the MySQL, Redis, and RabbitMQ connection settings in
`src/main/resources/application.yaml`. Supply local credentials through
environment variables such as `SPRING_DATASOURCE_USERNAME` and
`SPRING_DATASOURCE_PASSWORD`.

[RedissonConfig.java](src/main/java/com/hmdp/config/RedissonConfig.java)
sets the Redis address separately. If Redis runs elsewhere, update the
address there as well.

### 4. Build and run

```bash
mvn clean package
java -jar target/hm-dianping-1.0.0-SNAPSHOT.jar
```

The build runs the integration tests. Use a development database and Redis
instance, as some tests populate caches and generate login tokens.

Once the application starts, request the list of shop categories on the
default port.

```bash
curl http://localhost:8081/shop-type/list
```

## Project structure

```text
src/main/java/com/hmdp/
├── config/       Spring MVC, Redis, and Caffeine configuration
├── controller/   HTTP endpoints
├── dto/          Request and response objects
├── entity/       Database models
├── listener/     RabbitMQ consumers
├── mapper/       MyBatis-Plus data access interfaces
├── service/      Service interfaces and implementations
└── utils/        Cache helpers, Redis keys, and shared utilities
```

SQL, MyBatis mapper XML, and Redis Lua scripts live in
[`src/main/resources/`](src/main/resources/). Integration tests live in
[`src/test/java/com/hmdp/`](src/test/java/com/hmdp/).

## Maintainer

Young

This project is intended for study and research.
