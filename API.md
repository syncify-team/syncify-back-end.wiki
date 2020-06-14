List of endpoints

Updated db diagram Beta - https://dbdiagram.io/d/5ee4c8d29ea313663b3a7d95

## Users
### Mutations
**createUser**
* Do not create a user with the same email address or Auth0_id

**updateUser**
* Change name, image url, username, email address

**deleteUser**

### Queries
**findUsersByInput**
* Search term can be name, username or email address
* Return list of users (first_name, last_name, username, photo)
_Bonus - return activity_status to show if user is active_

> ### Excess
> **allUsers**
> * Return all users (useful for dev but not in API)

> **userByAuthId**
> * Search by auth0id
> * Return single user

> **findUserById**
> * Search for user by an id
> * Return single user

## Friendships
### Mutations
 **createFriendship**
 * Do not create duplicate friendship (check user_ids)
 * User cannot be a friend with themself

 **deleteFriendship**

### Queries
**friendsList**
Search a user_id
Return list of friends (first_name, last_name, username, photo)
_Bonus - return activity_status to show if user is active_

> ### Excess:
> allFriendships
> * Return all friendships (useful for dev but not in API)

 ## EpisodeStatus
### Mutations
**createEpisodeStatus**
* Record episode_id, user_id
* Set playing = true
* Set startUTC = now
* Set completed = 0

**pauseEpisode**
S* et playing = false
* Set positionWhilstPaused = milliseconds in track

**continueEpisode**
* Set playing = true
* Set startUTC = now - positionWhilstPaused

**completeEpisode**
* Set playing = false
* Set completed += 1

### Queries
**userListenHistory**
* Input user_id
* Return all episodesStatuses user listened to in date order + user profile
**episodeStatusById**
* Input episodeStatus id
* Return episode, position, friends listening

> ### Nice to have

> **usersListeningToThisEpisode**
> * Input episode id
> * Return users listening to the episode currently, identify friends and non-friends

> **friendsCurrentlyListening**
> * Input user_id
> * Return list of friends that have an episode playing

> **friendsActiveEpisodes**
> * Input user_id
> * Return list of episodes (grouped by episode_id) with list of users listening

> **friendsActivePodcasts**
> * Input user_id
> * Return list of podcasts (grouped by podcast_id) with list of users listening

> **friendsAllTimeEpisodes**
> * Input user_id
> * Return list of episodes (grouped by episode_id) with list of users who listened

> **friendsAllTimePodcasts**
> * Input user_id
> * Return list of podcasts (grouped by podcast_id) with list of users who listened

> > ### Cool to have but totally not essential

> > **globalActiveEpisodes**
> > * Return list of episodes (grouped by episode_id) with list of users(friends) listening and total number of users

> > **globalActivePodcasts**
> > * Return list of podcasts (grouped by podcast_id) with list of users(friends) listening and total number of users

> > **globalAllTimeEpisodes**
> > * Return list of episodes (grouped by episode_id) with list of users(friends) who listened and total number of users

> > **globalAllTimePodcasts**
> > * Return list of podcasts (grouped by podcast_id) with list of users(friends who listened and total number of users



> ## Podcasts

> ### Mutations

> **createPodcast**
> * podcast_title, url, author, owner, image_url
> * Do not create a duplicate podcast

> **updatePodcast**
> * Allow update of any item in row
> * deletePodcast

> ### Queries

> **searchPodcasts**
> * Input search term (allow podcast_title, author, owner)
> * Return list of podcasts

> **getPodcastEpisodes**
> * Input podcast_id
> * Return list of episodes


> ## Episodes

> ### Mutations

> **createEpisode**
> * episode_title, podcast_id, image_url, description, episode_url
> * Do not create a duplicate episode

> **updateEpisode**
> * Allow update of episode_title, image_url, description, episode_url

> **deleteEpisode**

> ### Queries
> See “usersListeningToThisEpisode”

> **searchEpisodes**
> * Input search term (allow episode_title, author, owner)
> * Return list of podcasts

> **getPodcastEpisodes**
> * Input podcast_id
> * Return list of episodes
