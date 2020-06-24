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
	  "auth0_id": "zxcv",
          "image_url": "https://www.thestatesman.com/wp-content/uploads/2017/08/1493458748-beauty-face-517.jpg"
  }
}
```
### Delete a user
```
mutation deleteUser{
  deleteUser(id: "1")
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

## EpisodeStatus
### createEpisodeStatus

#### Starting a new episode
Not required values are auto-assigned during creation:
* `is_playing` => true
* `completed' => false
* `timestamp_in_episode` => 0
* 'utc_start_time` => Date.now()
```
mutation createEpisodeStatus($input: EpisodeStatusCreationInput!){
  createEpisodeStatus(input: $input){
    id
    user_id
    duration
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
```
{
  "input": {
    "user_id": "1",
    "duration": "31265436",
    "publish_date": "2018-06-21T14:34:48.000Z",
    "episode_title": "Chapter Ten: One Year Later",
    "episode_description": "What does the future hold for the ISIS returnee who confessed to murder? And what does he believe now?",
    "episode_image_url": "https://content.production.cdn.art19.com/images/e6/93/c9/1b/e693c91b-a3e3-461a-bad2-58c934974872/b9c75492b00c01af5065c0f1451d489ccd1df17a0d1388d3a1ab24263920ce53721871f25d6fe29b57df2b494d54a97eb2a764ffe276e394cf01cdf291ee3443.jpeg",
    "episode_file_url": "https://dts.podtrac.com/redirect.mp3/rss.art19.com/episodes/2882a863-84a2-40a3-b70a-c5d45bd9c57c.mp3",
    "podcast_title": "Caliphate",
    "podcast_author": "The New York Times"
  }
}
```

#### Joining an episode mid-way
When the user starts listening to an episode 'in sync' with someone else they do not begin at the start. You would expect to assign a different `utc_start_time` and `timestamp_in_episode`.
We do not need to do this as the user will start at the `timestamp_in_episode` of the user they are following and will not use the database values. When they `pausePlayingEpisode()` it will update the database with the correct values for when they start again.

#### Testing
For creating a bunch of different episode statuses (some of which are mid-way), create some with the values of `utc_start_time` and `timestamp_in_episode`.
Do not use quickly made up data for the podcast values as then you won't see an episode in the app.
A set of episode status value mutations are provided in 'test data' section.

### deleteEpisodeStatus
```
mutation deleteEpisodeStatus{
  deleteEpisodeStatus(id: "6")
}
```

### pausePlayingEpisode
```
mutation pausePlayingEpisode($input: ControlEpisodeStatus!){
  pausePlayingEpisode(input: $input){
    id
    timestamp_in_episode
  }
}
```
### continuePausedEpisode
```
mutation continuePausedEpisode($input: ControlEpisodeStatus!){
  continuePausedEpisode(input: $input){
    id
    timestamp_in_episode
    is_playing
    utc_time_start
  }
}
```

### completePlayingEpisode
```
mutation completePlayingEpisode($input: ControlEpisodeStatus!){
  completePlayingEpisode(input: $input){
    id
    is_playing
    completed
  }
}
```



## Not currently in use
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