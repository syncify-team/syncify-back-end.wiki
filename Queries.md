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