# Open Api Doc Structure

open api basic structure

https://swagger.io/docs/specification/basic-structure/

data type and format

https://swagger.io/specification/#dataTypes

# meta data

## info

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

## servers

https://swagger.io/docs/specification/api-host-and-base-path/

* url
  * specifies the api server and base URL
  * define one or several servers, such as production and sandbox
* description(optional)
  * api server description: 「for develop」, 「for production」.. etc
* variables(optional)
  * url part variables

example
```
servers:
  -
    url: '{schema}://localhost'
    description: 'local develop server'
    variables:
      schema:
        enum:
          - https
          - http
        default: https
```

# Paths and Operations

The paths section defines individual endpoints (paths) in your API

* paths
  * Path Parameters
    * https://swagger.io/docs/specification/describing-parameters/#path-parameters
  * query string path
    * https://swagger.io/docs/specification/describing-parameters/#query-parameters
* operationId
  * unique string used to identify an operation
* tags(optional)
  * grouping tag name
    * https://swagger.io/docs/specification/grouping-operations-with-tags/
* summary(optional)
  * Paths may have an optional short summary 
* description(optional)
  * longer description for documentation purposes
* externalDocs(optional)
  * used to reference an external resource that contains additional documentation
* deprecated(optional)
  * Ymark specific operations as deprecated to indicate that they should be transitioned out of usage

example
```
paths:
  /users/{id}:
    get:
      tags:
        - Users
      summary: Gets a user by ID.
      description: >
        A detailed description of the operation.
        Use markdown for rich text representation,
        such as **bold**, *italic*, and [links](https://swagger.io).
      operationId: getUserById
      parameters:
        - name: id
          in: path
          description: User ID
          required: true
          schema:
            type: integer
            format: int64
      responses:
        '200':
          description: Successful operation
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/User'
      externalDocs:
        description: Learn more about user operations provided by this API.
        url: http://api.example.com/docs/user-operations/
```

# component

components/schemas section lets you define common data structures used in your API

## parameters

* Common Parameters for Various Paths

```
components:
  parameters:
    offset:
      in: query
paths:
  /users:
    get:
      parameters:
        - $ref: '#/components/parameters/offset'
```

## requestBody

Request bodies are typically used with “create” and “update” operations (POST, PUT, PATCH).

https://swagger.io/docs/specification/describing-request-body/

```
paths:
  /pets:
    post:
      summary: Add a new pet
      requestBody:
        $ref: '#/components/requestBodies/PetBody'
components:
  requestBodies:
    PetBody:
      description: A JSON object containing pet information
      required: true
      content:
        application/json:
          schema:
            $ref: '#/components/schemas/Pet'
```

## responses

API specification needs to specify the responses for all API operations
If multiple operations return the same response (status code and data), you can define it in the responses section of the global components object and then reference that definition via $ref at the operation level. This is useful for error responses with the same status codes and response body.

https://swagger.io/docs/specification/describing-responses/

```
paths:
  /users:
    get:
      summary: Gets a list of users.
      response:
        '200':
          description: OK
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/ArrayOfUsers'
        '401':
          $ref: '#/components/responses/Unauthorized'
components:
  responses:
    NotFound:
      description: The specified resource was not found
      content:
        application/json:
          schema:
            $ref: '#/components/schemas/Error'
```

## Data Models (Schemas)

/components/schemas/xxx data model definition

https://swagger.io/docs/specification/data-models/

* Data Types
  * https://swagger.io/docs/specification/data-models/data-types/
* Enums
  * https://swagger.io/docs/specification/data-models/enums/
* Dictionaries, HashMaps and Associative Arrays
  * https://swagger.io/docs/specification/data-models/dictionaries/

# authentication

https://swagger.io/docs/specification/authentication/
