## 1. Failed to determine a suitable driver class
**Description**  
When started BookstoreApplication, got the error
`Failed to configure a DataSource: 'url' attribute is not specified and no embedded datasource could be configured.

Reason: Failed to determine a suitable driver class`
**Reason**  
Configuration Server hadn't ran properly.

## 2. Github Action Docker does not deploy Order Service
**Description**  
Like the title  
**Reason**  
Haven't list services on Docker Actions  
**Solution**  
Udpdate _docker-image.yml_

## 3. Cannot start mongodb containers

**Description**  
**docker-compose.yml**  
```
mongodb:
    image: mongo:latest
    restart: always
    ports:
      - "27017:27017"
    environment:
      - MONGO_INITDB_DATABASE=book
      - MONGO_INITDB_ROOT_USERNAME=book
      - MONGO_INITDB_ROOT_PASSWORD=book
    volumes:
      - mongodb:/data/db
      - mongoconfig:/data/configdb
```
**Container's log**  
[Error log](https://pastebin.com/ugM5Sptr)  
**Solution**  
TODO

## 4. Could not pull maven dependencies from Github packages

```
Cannot resolve authentication failed for https://maven.pkg.github.com/luanvuhlu/bookstore-openapi/com/luanvv/bookstore/product/product-api/1.0.0/product-api-1.0.0.pom, status: 401 Unauthorized
```
**Solution** Follow this guide [Working with the Apache Maven registry](https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-apache-maven-registry)