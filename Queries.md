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

### user
```
{
  user(id: "1"){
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

# EpisodeStatus
### episodeStatusById
Retrieve details of a single episode status
```
query{
  episodeStatusById(id: "1"){
    id
    user_id
    completed
    is_playing
    duration
    utc_time_start
    publish_date
    episode_title
    episode_description
    episode_image_url
    episode_file_url
    podcast_title
    podcast_author
  }
}
```


### userListenHistory
Get all episode statuses from a users history
```
query{
  userListenHistory(userId: "1"){
    id
    user_id
    completed
    is_playing
    duration
    utc_time_start
    publish_date
    episode_title
    episode_description
    episode_image_url
    episode_file_url
    podcast_title
    podcast_author
  }
}
```


### usersListeningToThisEpisode
Get a list of users who have listened to an episode
```
query usersListeningToThisEpisode($input: EpisodeGenerics!){
  usersListeningToThisEpisode(input: $input){
    id
    username
    email
    first_name
    last_name
    image_url
  }
}
```

```
{
  "input": {
	  "episode_title":"The Time Machine",
	  "podcast_title":"Hidden Brain"
  }
}
```

### activeFriendsEpisodes
* Return list of friends that have an episode playing
```
 query activeFriendsEpisodes($userId: ID!){
  activeFriendsEpisodes(userId: $userId){
    id
    is_playing
    duration
    utc_time_start
    publish_date
    episode_title
    episode_description
    episode_image_url
    episode_file_url
    podcast_title
    podcast_author
    user_id
    username
    user_img_url
  }
}
```

### activeUsersEpisodes
* Return list of all users that have an episode playing
```
 query activeUsersEpisodes($userId: ID!){
  activeUsersEpisodes(userId: $userId){
    id
    is_playing
    duration
    utc_time_start
    publish_date
    episode_title
    episode_description
    episode_image_url
    episode_file_url
    podcast_title
    podcast_author
    user_id
    username
    user_img_url
  }
}
```

### recentFriendsEpisodes
* Return list of all users that have an episode playing
```
 query recentFriendsEpisodes($userId: ID!){
  recentFriendsEpisodes(userId: $userId){
    id
    is_playing
    duration
    utc_time_start
    publish_date
    episode_title
    episode_description
    episode_image_url
    episode_file_url
    podcast_title
    podcast_author
    user_id
    username
    user_img_url
  }
}
```




### episodeStatuseees
Retrieve details of all episode statuses
```
query{
  episodeStatuseees{
    id
    user_id
    completed
    is_playing
    duration
    utc_time_start
    publish_date
    episode_title
    episode_description
    episode_image_url
    episode_file_url
    podcast_title
    podcast_author
  }
}