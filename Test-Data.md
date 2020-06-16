## New episode statuses
### query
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
### Variables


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

```
{
  "input": {
    "user_id": "1",
    "duration": "25857462",
    "publish_date": "2018-06-14T19:45:00.000Z",
    "episode_title": "Chapter Nine: Prisoners, Part One",
    "episode_description": "\n        <p>Slavery was enmeshed in the theology of ISIS. Rukmini speaks to an ISIS detainee who challenges her to find the girl he enslaved. She does.</p>\n     ",
    "episode_image_url": "https://content.production.cdn.art19.com/images/e6/93/c9/1b/e693c91b-a3e3-461a-bad2-58c934974872/b9c75492b00c01af5065c0f1451d489ccd1df17a0d1388d3a1ab24263920ce53721871f25d6fe29b57df2b494d54a97eb2a764ffe276e394cf01cdf291ee3443.jpeg",
    "episode_file_url": "https://dts.podtrac.com/redirect.mp3/rss.art19.com/episodes/ab99dbf5-73ac-4286-8d77-74d5f431f76d.mp3",
    "podcast_title": "Caliphate",
    "podcast_author": "The New York Times"
  }
}
```

```
{
  "input": {
    "user_id": "1",
    "duration": "25793515",
    "publish_date": "2018-06-14T09:55:00.000Z",
    "episode_title": "Chapter Nine: Prisoners, Part Two",
    "episode_description": "\n        <p>After three years in ISIS captivity, a young Yazidi girl returns to her family. Rukmini is there to witness it.</p>\n      ",
    "episode_image_url": "https://content.production.cdn.art19.com/images/e6/93/c9/1b/e693c91b-a3e3-461a-bad2-58c934974872/b9c75492b00c01af5065c0f1451d489ccd1df17a0d1388d3a1ab24263920ce53721871f25d6fe29b57df2b494d54a97eb2a764ffe276e394cf01cdf291ee3443.jpeg",
    "episode_file_url": "https://dts.podtrac.com/redirect.mp3/rss.art19.com/episodes/d38d597c-660b-4e2c-b535-cd84b9879ce3.mp3",
    "podcast_title": "Caliphate",
    "podcast_author": "The New York Times"
  }
}
```


## Part played episode statuses
### query

### Variables
```
{
  "input": {
    "user_id": "3",
    "timestamp_in_episode": "2873500",
    "duration": "5240856",
    "publish_date": "2020-05-30T00:46:25.000Z",
    "episode_title": "The Time Machine",
    "episode_description": "In recent months, many of us have looked back with longing at our lives before COVID-19. For many of us, that world was one of bustle and activity — marked by scenes of packed restaurants, crowded subway cars, and chaotic playgrounds. In this audio essay, Shankar discusses our wistfulness for the world before the pandemic, and why such nostalgia can actually help to orient us toward the future.",
    "episode_image_url": "https://media.npr.org/assets/img/2020/05/29/gettyimages-461131369_wide-3a98c80d705e3af4bce1ceb72741771a6860483a.jpg?s=1400",
    "episode_file_url": "https://play.podtrac.com/npr-510308/edge1.pod.npr.org/anon.npr-mp3/npr/hiddenbrain/2020/05/20200529_hiddenbrain_hb_p_the_time_machine_817pm.mp3?awCollectionId=510308&awEpisodeId=865143353&aw_0_1st.cv=yes&orgId=1&topicId=1029&aggIds=423302056,812054919&d=328&p=510308&story=865143353&t=podcast&e=865143353&size=5240856&ft=pod&f=510308",
    "podcast_title": "Hidden Brain",
    "podcast_author": "NPR"
  }
}
```