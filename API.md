## Users
### Mutations
1. **createUser**
* Do not create a user with the same email address or Auth0_id

2. **updateUser**
* Change name, image url, username, email address

3. **deleteUser**
* Removes user from database

4. **signIn**
Takes a token as input and signs the user in or creates a new user. Returns the users details.

### Queries
1. **findUsersByInput**
* Search term can be name, username or email address
* Return list of users (first_name, last_name, username, photo)
_Bonus - return activity_status to show if user is active_

2. **findUserById**
* Search for user by an id
* Return single user

3. **userByAuthId**
* Search by auth0id
* Return single user

> ### Excess
> 4. **allUsers**
> * Return all users (useful for dev but not in API)




## Friendships
_(followers but not renamed yet)_
### Mutations
1.  **createFriendship**
 * Do not create duplicate friendship (check user_ids)
 * User cannot be a friend with themself

2. **deleteFriendship**

### Queries
1. **friendsList**
Search a user_id
Return list of friends (first_name, last_name, username, photo)
_Bonus - return activity_status to show if user is active_

> ### Excess:
> 2. **friendships**
> * Return all friendships (useful for dev but not in API)

 ## EpisodeStatus
### Mutations
1. **createEpisodeStatus**
* Record episode_id, user_id
* Set playing = true
* Set startUTC = now
* Set completed = 0

2. **pausePlayingEpisode**
* Set playing = false
* Set positionWhilstPaused = milliseconds in track

3. **continuePausedEpisode**
* Set playing = true
* Set startUTC = now - positionWhilstPaused

4. **completePlayingEpisode**
* Set playing = false
* Set completed += 1

### Queries
1. **userListenHistory**
* Input user_id
* Return all episodesStatuses user listened to in date order + user profile

2. **episodeStatusById**
* Input episodeStatus id
* Return episode, position, friends listening

3. **usersListeningToThisEpisode**
* Input episode id
* Return users listening to the episode currently, identify friends and non-friends

4. **activeFriendsEpisodes**
* Input user_id
* Return list of friends that have an episode playing

5. **activeUsersEpisodes**
* Input user_id
* Return list of all users that have an episode playing


> ###### Excess
> **episodeStatuseees
> * Returns all episode statuses created


> ### Nice to have

> 5. **friendsActiveEpisodes**
> * Input user_id
> * Return list of episodes (grouped by episode_id) with list of users listening

> 6. **friendsActivePodcasts**
> * Input user_id
> * Return list of podcasts (grouped by podcast_id) with list of users listening

> 7. **friendsAllTimeEpisodes**
> * Input user_id
> * Return list of episodes (grouped by episode_id) with list of users who listened

> 8. **friendsAllTimePodcasts**
> * Input user_id
> * Return list of podcasts (grouped by podcast_id) with list of users who listened

> > ### Cool to have but totally not essential

> > 9. **globalActiveEpisodes**
> > * Return list of episodes (grouped by episode_id) with list of users(friends) listening and total number of users

> > 10. **globalActivePodcasts**
> > * Return list of podcasts (grouped by podcast_id) with list of users(friends) listening and total number of users

> > 11. **globalAllTimeEpisodes**
> > * Return list of episodes (grouped by episode_id) with list of users(friends) who listened and total number of users

> > 12. **globalAllTimePodcasts**
> > * Return list of podcasts (grouped by podcast_id) with list of users(friends who listened and total number of users



> ## Podcasts

> ### Mutations

> 1. **createPodcast**
> * podcast_title, url, author, owner, image_url
> * Do not create a duplicate podcast

> 2. **updatePodcast**
> * Allow update of any item in row
> * deletePodcast

> ### Queries

> 1. **searchPodcasts**
> * Input search term (allow podcast_title, author, owner)
> * Return list of podcasts

> 2. **getPodcastEpisodes**
> * Input podcast_id
> * Return list of episodes


> ## Episodes

> ### Mutations

> 1. **createEpisode**
> * episode_title, podcast_id, image_url, description, episode_url
> * Do not create a duplicate episode

> 2. **updateEpisode**
> * Allow update of episode_title, image_url, description, episode_url

> 3. **deleteEpisode**

> ### Queries
> See “usersListeningToThisEpisode”

> 1. **searchEpisodes**
> * Input search term (allow episode_title, author, owner)
> * Return list of podcasts

> 2. **getPodcastEpisodes**
> * Input podcast_id
> * Return list of episodes
