openapi: 3.0.3
info:
  title: Книги-Авторы
  description: API for bookstore
  version: "1.0.0"
  contact:
    name: API Support
    url: 'http://www.example.com/support'
    email: support@example.com
  license:
    name: Apache 2.0
    url: 'https://www.apache.org/licenses/LICENSE-2.0.html'
servers:
  # Added by API Auto Mocking Plugin
  - description: SwaggerHub API Auto Mocking
    url: https://virtserver.swaggerhub.com/SERGBAZHKO/apihome/1.0.0
  - url: 'https://api.example.com/v1'
    description: Production server
  - url: 'https://api-staging.example.com/v1'
    description: Staging server
paths:
  /books:
    get:
      summary: Все книги
      tags:
        - search
      responses:
        '200':
          description: Все книги магазина
          content:
            application/json:
              schema:
                type: array
                items:
                  $ref: '#/components/schemas/book'
    post:
      summary: Создание новой книги
      tags:
        - create
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/book'
      responses:
        '201':
          description: Книга сохранена успешно.
  /authors:
    get:
      summary: Все авторы
      tags:
        - search
      responses:
        '200':
          description: Все авторы магазина
          content:
            application/json:
              schema:
                type: array
                items:
                  $ref: '#/components/schemas/author'
    post:
      summary: Создание нового автора
      tags:
        - create
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/author'
      responses:
        '201':
          description: Книга сохранена успешно.
  /books/{Id}:
    get:
      summary: Поиск книги по id
      tags:
        - search
      parameters:
        - in: path
          name: Id
          required: true
          schema:
            type: integer
      responses:
        '200':
          description: Книга найдена успешно
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/book'
    put:
      summary: Редактирование книги
      tags:
        - update
      parameters:
        - in: path
          name: Id
          required: true
          schema:
            type: integer
      responses:
        '201':
          description: Книга сохранена успешно.
        '400':
          description: Книга не найдена.
  /authors/{Id}:
    get:
      summary: Поиск автора по id
      tags:
        - search
      parameters:
        - in: path
          name: Id
          required: true
          schema:
            type: integer
      responses:
        '200':
          description: Автор найдена успешно
        '400':
          description: Автор не найден         
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/book'
    put:
      summary: Редактирование автора
      tags:
        - update
      parameters:
        - in: path
          name: Id
          required: true
          schema:
            type: integer
      responses:
        '201':
          description: Автор сохранен успешно.
        '400':
          description: Автор не найдена.
components:
  schemas:
    book:
      type: object
      properties:
        id:
          type: integer
          format: int64
        name:
          type: string
        date_edition:
          type: string
          format: date
        authorid:
          type: integer
      required:
        - id
        - name
        - date_edition
        - authorid
    author:
      type: object
      properties:
        id:
          type: integer
          format: int64
        first_name:
          type: string
        last_name:
          type: string
        birthdate:
          type: string
          format: date
      required:
        - id
        - first_name
        - last_name
  securitySchemes:
    ApiKeyAuth:
      type: apiKey
      in: header
      name: X-API-KEY
security:
  - ApiKeyAuth: []
tags:
  - name: Items
    description: API endpoints related to item management
externalDocs:
  description: Find out more about our API
  url: 'https://example.com/api-documentation'
