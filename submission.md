## AI Usage

I asked Claude to walk me through the structure of the project and explain to me the data flow of the notification service. When working on a bug, I asked Claude to give me hints and verified my suspicions with Claude. For Bug #2 in particular, there is no existing test file and the bug is not visible in seed_data.py given the query time, so I asked Claude to generate a test case close to the 24 hr boundary that would surface the bug. I asked Claude if working on the bug at a different time would cause the bug to surface from the seed data. Claude initially answered no, which I did not completely believe. I reworded my question, and this time, Claude answered that time between seeding the data and calling the end point is what determines whether the bug is visible, which is more believable to me.

## Codebase Map

`models.py` holds the data for User, Song, Playlist, Rating, ListeningEvent, and Notification. Routes call services. The routes are `songs.py` (search and rate songs), `playlists.py` (create, view, and add to a playlist), `users.py` (view a user, their streak and notifications), and `feed.py` (see listening information of friends). Services include `search_service.py` (search songs), `playlist_service.py` (create and read playlists), `notification_service.py`, etc.

Data flow for the notification service goes like this: someone adds a song to a playlist, and if that song is originally shared by someone else, a notification is sent to the original sharer to let them know that a user has added their song.

Pattern I noticed: the notification service is only activated when someone adds a song, not for other actions like rating a song. 

## Bugs Root Cause Analysis

### Bug 1: My listening streak keeps resetting (Issue #1)

**Reproduction**

`tests/test_streaks.py` contains tests for the streak service. I ran it, and `update_listening_streak(u, sunday)` failed. 

**Root cause investigation**

The bug states that `streak_service.py` is the affected service, so I looked at that file. The file contains a few functions, and `update_listening_streak` seems to be the relevant one, since the bug is an issue with updating the streak. I then examined the code of the function - I read the docstring to get an idea of the intended logic and looked at the code to see if it matches the intention. 

**Root cause**

In the `update_listening_streak` function, the if-else block for incrementing a streak is:

```python
elif days_since_last == 1 and today.weekday() != 6:
    user.listening_streak += 1
```
`today.weekday() != 6` is an extra condition, making this block only run if days_since_last == 1 and today is not a Sunday. In other words, if today is a Sunday, this block would not run, and the `else` block resetting `user.listening_streak` at 1 is run instead.

**Fix**

I removed `and today.weekday() != 6`.

**Check**

Running `tests/test_streaks.py` again, all tests pass.

---

### Bug 2: Friends Listening Now shows people from yesterday (Issue #2)

**Reproduction**

I asked Claude to verify the bug by generating a user with a friend who listened to something near the 24 hour threshold (e.g. 20 hours). Claude's example confirmed that if right now is 7pm, the friend who listened at 11pm the previous day (20 hours ago) would still show up in the feed.

**Root cause investigation**

The bug states that `feed_service.py` is the affected service. I opened that file, which contains two functions. Since this bug is time sensitive, `get_friends_listening_now` seems to be the relevant one. The bug is about friends from yesterday showing up today, so I suspected the code `RECENT_THRESHOLD = timedelta(hours=24)` and `cutoff = datetime.now(timezone.utc) - RECENT_THRESHOLD` may be relevant.

**Root cause**

```python
RECENT_THRESHOLD = timedelta(hours=24)
cutoff = datetime.now(timezone.utc) - RECENT_THRESHOLD
```
This literally includes friends from the last 24 hours, which might cross a day's boundary. 

**Fix**

I changed the cutoff to 12am of the current day.

**Check**

Claude ran the example that it used to reproduce the bug again, and this time, that friend was excluded as expected.

---

### Bug 3: The last song in a playlist never shows up (Issue #5)

**Reproduction**

`pytest tests/test_playlists.py` fails at `test_playlist_returns_all_songs` and `test_playlist_returns_songs_in_order` because the last song is missing.

**Root cause investigation**

The bug states that the affected service is `playlist_service.py`. Since the bug is about a missing song in a returned playlist, I examined the function `get_playlist_songs` most closely. 

**Root cause**

`get_playlist_songs` returns `[song.to_dict() for song in songs[:-1]]`. When specifying the range to slice a list, Python excludes the last index. Here, the last index is `-1` which is the last element, but since Python excludes this index, the returned list stops at the second to last element instead of the last element. 

**Fix**

I removed `[:-1]` altogether since we are returning the whole list. 

**Check**

Running `pytest tests/test_playlists.py` again shows all tests pass.