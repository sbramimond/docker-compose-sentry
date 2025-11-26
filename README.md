# Docker compose sentry

``` bash
docker run --rm sentry config generate-secret-key
docker-compose up -d
docker-compose exec sentry sentry upgrade # 创建用户和密码.
docker inspect sentry_postgres_1 | grep POSTGRES_USER
```
