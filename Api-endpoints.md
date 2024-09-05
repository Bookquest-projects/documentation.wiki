# API
All developed endpoints are included in this section. Each type of endpoint has its own file in the backend repository to help structure the folders and regroup similar calls.

#### Auth

<details>
 <summary><code>POST</code> <code><b>/auth/login</b></code></summary>


##### Parameters

###### Body parameters

`username` *required* string

`password` *required* string

##### Responses

```json
{
  "access_token": "string"
}
```

</details>

<details>
 <summary><code>POST</code> <code><b>/auth/register</b></code></summary>


##### Parameters

###### Body parameters

`username` *required* string

`password` *required* string

##### Responses

```json
{
  "access_token": "string"
}
```

</details>

<details>
 <summary><code>POST</code> <code><b>/auth/logout</b></code></summary>


##### Parameters

###### Body parameters

`username` *required* string

`password` *required* string

##### Responses

```json
{
  "msg": "string"
}
```

</details>

------------------------------------------------------------------------------------------

#### Books

<details>
 <summary><code>POST</code> <code><b>/books/scan</b></code></summary>


##### Parameters

###### Body parameters

`image` *required* string

##### Responses

```json
{
  "title": "string",
  "subtitle": "string",
  "publisher": "string",
  "published_date": "string",
  "description": "string",
  "authors": [
    "string"
  ],
  "page_count": number,
  "categories": [
    "string"
  ],
  "average_rating": number,
  "ratings_count": number,
  "isbn_10": "string",
  "isbn_13": "string",
  "image_link": "string",
  "language": "string"
}
```

</details>

<details>
 <summary><code>GET</code> <code><b>/books/{isbn}</b></code></summary>


##### Parameters

###### Path parameters

`isbn` *required* string

##### Responses

```json
{
  "title": "string",
  "subtitle": "string",
  "publisher": "string",
  "published_date": "string",
  "description": "string",
  "authors": [
    "string"
  ],
  "page_count": number,
  "categories": [
    "string"
  ],
  "average_rating": number,
  "ratings_count": number,
  "isbn_10": "string",
  "isbn_13": "string",
  "image_link": "string",
  "language": "string"
}
```

</details>

<details>
 <summary><code>GET</code> <code><b>/books/{isbn}/recommendations</b></code></summary>


##### Parameters

###### Path parameters

`isbn` *required* string

##### Responses

```json
[
  {
  "title": "string",
  "subtitle": "string",
  "publisher": "string",
  "published_date": "string",
  "description": "string",
  "authors": [
    "string"
  ],
  "page_count": number,
  "categories": [
    "string"
  ],
  "average_rating": number,
  "ratings_count": number,
  "isbn_10": "string",
  "isbn_13": "string",
  "image_link": "string",
  "language": "string"
  }, 
    ...
]
```

</details>

<details>
 <summary><code>GET</code> <code><b>/books/authors/{author}</b></code></summary>


##### Parameters

###### Path parameters

`author` *required* string

##### Responses

```json
[
  {
  "title": "string",
  "subtitle": "string",
  "publisher": "string",
  "published_date": "string",
  "description": "string",
  "authors": [
    "string"
  ],
  "page_count": number,
  "categories": [
    "string"
  ],
  "average_rating": number,
  "ratings_count": number,
  "isbn_10": "string",
  "isbn_13": "string",
  "image_link": "string",
  "language": "string"
  }, 
    ...
]
```

</details>

------------------------------------------------------------------------------------------

#### Bookshelf

<details>
 <summary><code>GET</code> <code><b>/bookshelf</b></code></summary>


##### Parameters

###### Path parameters

None

##### Responses

```json
{
   "favorite" : [
     {
       "title": "string",
       "subtitle": "string",
       "publisher": "string",
       "published_date": "string",
       "description": "string",
       "authors": [
         "string"
       ],
       "page_count": number,
       "categories": [
         "string"
       ],
       "average_rating": number,
       "ratings_count": number,
       "isbn_10": "string",
       "isbn_13": "string",
       "image_link": "string",
       "language": "string"
      }, ...
   ],
   "reading" : [
       ...
   ], ...
}
```

</details>

------------------------------------------------------------------------------------------

#### Review

<details>
 <summary><code>GET</code> <code><b>/reviews/{isbn}</b></code></summary>


##### Parameters

###### Path parameters

`isbn` *required* string

##### Responses

```json
{
  "isbn_10": "string",
  "isbn_13": "string",
  "ratings": number,
  "favorite": boolean,
  "owned": boolean,
  "reading_date": "string",
  "reading_number": "number",
  "comment": "string",
}
```

</details>

<details>
 <summary><code>POST</code> <code><b>/reviews/{isbn}/bookshelf</b></code></summary>


##### Parameters

###### Path parameters

`isbn` *required* string

###### Body parameters

`name` *required* string

##### Responses

```json
{
    
}
```

</details>

<details>
 <summary><code>POST</code> <code><b>/reviews/{isbn}/favorites</b></code></summary>


##### Parameters

###### Path parameters

`isbn` *required* string

##### Responses

```json
{
    
}
```

</details>

<details>
 <summary><code>POST</code> <code><b>/reviews/{isbn}/owned</b></code></summary>


##### Parameters

###### Path parameters

`isbn` *required* string

##### Responses

```json
{
    
}
```

</details>