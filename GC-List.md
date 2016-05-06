`GET`

+ `/golfcourse-list?country__short_name=vn`: get gc in VN

+ `/golfcourse-list?name=Long`: search gc with name 

+ `/golfcourse-list/{id}/review`: get review of gc

+ `/golfcourse-list/{id}/event`: get event of gc

`POST`
+ /golfcourse-review/ : review golfcourse
 
Req:

```json
  {
    "title":"hello",
    "content":"Hello ehtere",
    "rating":4,
    "golfcourse":25
  }
```

+ /like/ : like gc
 
Req:

```json
  {
    "object_id": 3,
    "content_type": "golfcourse-review"
  }
```