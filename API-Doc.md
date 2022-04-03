# API
Documentation for the api of the instagram clone project. 

**Document should include:**

1. url/endpoint
2. description of endpoint
3. request parameters (for GET request)
4. request body example (for POST, PUT request)
5. example response
    1. status code (ex. 200, 404)
    2. message
    3. body

## API Summary
| Endpoint | GET | POST | PUT | DELETE |
|---|---|---|---|---|
| `/api/post` | &#x2611; | &#x2611; | ❌ | ❌ |
| `/api/post/{id}` | &#x2611; | ❌ | &#x2611; | &#x2611; |

## /api/post
### GET
#### Example request
```yaml
GET `/api/post` # Returns list of posts
GET `/api/post?id=3` # Return post with id 3
GET `/api/post?name=cat_lovers` # Return post with name cat_lovers
```

#### Query Parameter
| Parameter name | type | required | description |
|---|---|---|---|
| id | integer | no | id of post |
| author | string | no | author of post  |

#### Example Response
```javascript
{
  id: 1,
  author: "cat_lovers",
  created_at : "2016-01-07T12:44:33.959Z"
}
```

### POST
#### Example request
```yaml
POST `/api/post` # Create a new post
```

#### Example Request Body
```javascript
{
  id: 1,
  author: "cat_lovers",
  created_at : "2016-01-07T12:44:33.959Z"
}
```

#### Example Response
```javascript
{
  message: "Successfully created a post"
}
```

## /api/post/{id}
### GET 

### PUT

### DELETE
