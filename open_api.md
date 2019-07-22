# Open API

OpenApi for PHP document

http://zircote.com/swagger-php/

# Open Api Doc Structure

open api basic structure

https://swagger.io/docs/specification/basic-structure/

data type and format

https://swagger.io/specification/#dataTypes

## meta data

### info

* title
  * api name
* description(optional)
  * api description
* version
  * api version
  * semantic versioning with a three-part version number. The available versions are 3.0.0, 3.0.1, and 3.0.2; they are functionally the same.

example
```
info:
  title: Sample API
  description: Optional multiline or single-line description in [CommonMark](http://commonmark.org/help/) or HTML.
  version: 0.1.9
```

### servers

https://swagger.io/docs/specification/api-host-and-base-path/

* url
  * specifies the api server and base URL
  * define one or several servers, such as production and sandbox
* description
  * api server description: 「for develop」, 「for production」.. etc
* variables
  * url part variables
  * for example
```
servers:
  - url: {schema}://{customerId}.saas-app.com:{port}/v2
    variables:
      customerId:
        default: demo
        description: Customer ID assigned by the service provider
      port:
        enum:
          - '443'
          - '8443'
        default: '443'
      schema:
        enum:
          - https
          - http
        default: https
```

## Paths and Operations

The paths section defines individual endpoints (paths) in your API



## component

components/schemas section lets you define common data structures used in your API

## authentication

https://swagger.io/docs/specification/authentication/

# project Info

## OA INFO, SERVER

https://github.com/taka512/php_slim/blob/master/src/Controller/Api/HomeController.php