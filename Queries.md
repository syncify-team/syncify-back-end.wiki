# Users
### findUsersByInput
```
{
  findUsersByInput(userId: "1", searchTerm: "Sam"){
    id
    username
    email
    first_name
    last_name
    social_login_type
    auth0_id
    image_url
  }
}
```

# Friendships
### friendList
```
{
  friendList(id: "1"){
    friendship_id
    friend{
      id
      username
      first_name
      last_name
      image_url
    }
  }
}
```
Returns
```
{
    "data": {
        "friendList": [
            {
                "friendship_id": "1",
                "friend": {
                    "id": "2",
                    "username": "zxcv",
                    "first_name": "zxcv",
                    "last_name": "xcv",
                    "image_url": "https://www.thestatesman.com/wp-content/uploads/2017/08/1493458748-beauty-face-517.jpg"
                }
            },
            {
                "friendship_id": "2",
                "friend": {
                    "id": "3",
                    "username": "qwert",
                    "first_name": "qwer",
                    "last_name": "qwer",
                    "image_url": "https://www.thestatesman.com/wp-content/uploads/2017/08/1493458748-beauty-face-517.jpg"
                }
            }
        ]
    }
}

```