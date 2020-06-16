List of mutations that can be used to add / amend data in the database

## Users
### Create a user
```
mutation createUser($input: UserCreationInput!){
  createUser(input: $input){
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

```
{
  "input": {
	  "username":"zxcv",
	  "email":"zxcv@jbc.com",
	  "first_name":"zxcv",
	  "last_name":"xcv",
	  "social_login_type":"google-oauth2",
	  "auth0_id": "zxcv"
          "image_url": "https://www.thestatesman.com/wp-content/uploads/2017/08/1493458748-beauty-face-517.jpg"
  }
}
```

## Friendships
### Create Friendship
* user1_id = User who is following
* user2_id = User being followed
```
mutation createFriendship($input: FriendshipCreationInput!){
  createFriendship(input: $input){
    id
    user1_id
    user2_id
  }
}
```


```
{
  "input": {
    "user1_id": "1",
    "user2_id": "2"
  }
}
```


Not currently in use
> ## Episodes

> ### Create episodes
> ```
> mutation createEpisode($input: EpisodeCreationInput!){
>   createEpisode(input: $input){
>     id
>     episode_name
>     podcast_id
>   }
> }
> ```

> ```
> {
>   “input”: {
>     “episode_name”: “first episode!!!!“,
>     “podcast_id”: 1
>   }
> }
> ```

> ## Podcasts
> ### Create Podcast
> ```
> mutation createPodcast($input: PodcastCreationInput!){
>   createPodcast(input: $input){
>     id
>     podcast_name
>     rss_feed
>   }
> }
> ```


> ```
> {
>   "input": {
>     "podcast_name": "test_name",
>     "rss_feed": "test_rss"
>   }
> }
> ```