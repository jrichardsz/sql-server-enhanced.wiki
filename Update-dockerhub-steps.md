## Login


```
docker login
```

## Local build

```
docker build -t sql-server-enhanced:ubuntu-22.04-sql.2022.rtm-cu15-1.0.2 .
```

> Plus +1 to the minor version

## Tag

```
docker tag sql-server-enhanced:ubuntu-22.04-sql.2022.rtm-cu15-1.0.2 jrichardsz/sql-server-enhanced:ubuntu-22.04-sql.2022.rtm-cu15-1.0.2
```

## Push

```
docker push jrichardsz/sql-server-enhanced:ubuntu-22.04-sql.2022.rtm-cu15-1.0.2
```