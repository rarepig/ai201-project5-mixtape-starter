## 1. Codebase Map

### Data structure

**1) App**

This app runs by Flask for frontend and SQLAlchemy for database.

**2) Models**

`models.py` defines 7 SQLAlchemy models: `User`, `Tag`, `Song`, `ListeningEvent`, `Rating`, `Playlist`, and `Notification`.

There are three kinds of join tables: `Friendships` that represents the relation of user and friends, `SongTags` that classifies which tags apply to each song, `PlaylistEntries` that has information about what songs are in what playlists.

**3) Services**

`feed_service.py` defines two functions to show the recent activities of friends.

`notification_service.py` defines functions to create notifications and manage them. It also defines functions to gives user notifications for adding songs to playlist and rating songs.

`playlist_service.py` defines functions to create and manage a playlist and get songs from one.

`search_service.py` implements logics to search a song by its title or artist and get one by its id.

`streak_service.py` updates user's listening streak and has a function that gets user's streak value.

**4) Routes**

`feed.py` defines GET endpoints about function showing friends' activities.

`playlists.py` has two endpoints with POST methods and two with GET methods. It contains contents about making a playlist and managing it.

`songs.py` defines endpoints about searching songs, getting information about a song, and action when user rates or listens to a song.

`users.py` has endpoints about getting user information, showing users notifications, and marking them as read.

---

### Data flow

**user listens a song:**

`POST /<song_id>/listen` in `routes/songs.py` calls `streak_service.record_listening_event(user, song)` to create `ListeningEvent` and it then calls `streak_service.update_listening_streak(user, time)`. That function calculates day difference between today and the last date the user listened at. It then increases user's `user.listening_streak` by 1 if the gap is same as 1. If the gap is same as 0, it does nothing while streak resets to 1 in other cases.


---

### Pattern I noticed

Some join tables carry additional metadata beyond the relationship itself: 
`PlaylistEntries` stores an `order` column for song position, and playlists 
have an `is_collaborative` flag, so join tables aren't purely relational — 
they hold feature-specific state too.


---

## 2. Root Cause Analysis

### Issue #1: My listening streak keeps resetting

**How I reproduced it**

Using `flask shell`, I loaded an existing seeded `User` and manually set
`user.listening_streak = 7` and `user.last_listened_at` to a Saturday
(`2026-07-04`, UTC). I then simulated the user listening to a song the
next day, Sunday (`2026-07-05`), by calling
`update_listening_streak(user, sunday)` directly.

**Expected:** Since the gap between the two dates is exactly 1 day, the
streak should increment to `8`.

**Actual:** `user.listening_streak` was reset to `1`.

**How I found the root cause**

I read `streak_service.py` and traced the conditional branches in
`update_listening_streak`. The `elif` branch responsible for incrementing
the streak caught my attention because it included an extra condition
beyond the day-gap check: `today.weekday() != 6`. I confirmed my suspicion
by checking what `datetime.weekday()` returns for Sunday (`6`), which
matched the issue title referring to streak resets happening on a specific day.

**The root cause**

`update_listening_streak` only increments the streak when
`days_since_last == 1 and today.weekday() != 6`. Python's `weekday()`
returns `6` for Sunday, so this condition is false whenever the qualifying
day is a Sunday — even though the gap is exactly 1 day and should count as
a normal streak continuation. When the condition is false, execution falls
through to the `else` branch, which resets the streak to `1` instead of
incrementing it. Any user who listens on consecutive days that include a
Sunday has their streak incorrectly reset.

**My fix and side-effect check**

I removed the `and today.weekday() != 6` clause, leaving:
```python
elif days_since_last == 1:
    user.listening_streak += 1
```
so the streak increments whenever the gap is exactly one day, regardless
of weekday. I re-ran the reproduction test (Saturday → Sunday) and
confirmed `user.listening_streak` now correctly increments to `8`. I also
checked the `days_since_last == 0` (same-day) and `else` (gap > 1) branches
were untouched, so same-day listens and genuine streak breaks still behave
as before — only the erroneous Sunday exclusion was removed.

---

### Issue #2: Friends Listening Now shows people from yesterday

**How I reproduced it**

Using `flask shell`, I loaded an existing seeded `User` and one of their
friends. I created a `ListeningEvent` for that friend with `listened_at`
set to 25 hours before the current time — 1 hour past the
`RECENT_THRESHOLD` of 24 hours defined in `feed_service.py` — after first
clearing the friend's other listening events so the test wasn't affected
by unrelated recent activity. I then called `get_friends_listening_now(user.id)`
directly and checked whether the friend's ID appeared in the results.

**Expected:** Since the event is 25 hours old, the friend should NOT
appear in the results.

**Actual:** The friend's ID was present in the results (`True`), confirming
that events older than the threshold were still being included.

**How I found the root cause**

I compared the `listened_at` column definition in `models.py`
(`db.DateTime`, no `timezone=True`) against how it's written
(`record_listening_event` passes `datetime.now(timezone.utc)`, an
aware datetime) and how it's queried (`feed_service.py`'s `cutoff` is
also `datetime.now(timezone.utc)`, aware). In `flask shell`, I confirmed
that a freshly created `ListeningEvent`, once committed and re-fetched
from the database, had `listened_at.tzinfo` equal to `None` — the
timezone information was silently dropped by SQLite. I then confirmed
that comparing a naive and aware datetime directly in Python raises a
`TypeError`, but no such error occurs inside the SQL query — meaning the
comparison happens as a SQLite-level string comparison instead, which
doesn't fail loudly but produces incorrect ordering.

**The root cause**

`ListeningEvent.listened_at` is stored as a naive value once written to
SQLite, even though the application code always constructs it as
timezone-aware UTC. `get_friends_listening_now`'s `cutoff` value remains
timezone-aware. When SQLAlchemy translates the `>=` filter into SQL,
SQLite compares the two values as strings; the aware value's string
representation includes a UTC offset suffix that the naive value's
string does not, so the two are compared inconsistently and the recency
filter doesn't reliably exclude old events.

**My fix and side-effect check**

I attempted setting `db.DateTime(timezone=True)` on the column first, but
confirmed via `flask shell` that this made no difference — SQLite has no
native timezone-aware datetime type, so this is a no-op there. Instead, I
changed the comparison itself in `feed_service.py`:
```python
cutoff = (datetime.now(timezone.utc) - RECENT_THRESHOLD).replace(tzinfo=None)
```
making `cutoff` naive so it's compared consistently with the naive values
already stored in the database (both represent UTC under the hood). I
verified the fix two ways: an event 25 hours old was correctly excluded
(`False`), and — to check I hadn't accidentally broken the opposite case —
an event 1 hour old for the same friend was still correctly included
(`True`), confirming the recency window still works for genuinely recent
activity.

---

### Issue #5: The last song in a playlist never shows up

**How I reproduced it**

Using `flask shell`, I loaded an existing seeded `Playlist` and called
`get_playlist_songs(playlist.id)`, which returned 6 songs. I then queried
the `playlist_entries` join table directly, filtering by that same
`playlist_id`, and got a count of 7 entries.

**Expected:** `get_playlist_songs` should return all 7 songs in position order.

**Actual:** It returned only 6 — one fewer than the actual number of
entries, confirming the last song was being dropped.

**How I found the root cause**

I read `get_playlist_songs` in `playlist_service.py` end to end. The
query itself correctly orders all matching songs by position and calls
`.all()`, retrieving every row. The issue was in the return statement,
which builds the response list from `songs[:-1]` instead of `songs`. This
directly contradicted the function's own docstring, which states it
"returns all songs in the playlist" — the mismatch between documented and
actual behavior was what confirmed this was the exact point of failure,
not just a suspicious area.

**The root cause**

Python's `songs[:-1]` slice notation means "all elements except the
last one." Regardless of how many songs a playlist contains, the return
statement always drops the final song in position order before
converting to dicts. This is why the symptom is specifically "the last
song never shows up," rather than an intermittent or count-dependent issue.

**My fix and side-effect check**

I changed the return statement from `songs[:-1]` to `songs`, so no songs
are dropped. I re-ran the reproduction test and confirmed
`get_playlist_songs` now returns 7 songs, matching the actual count in
`playlist_entries`. As a side-effect check, I considered the boundary
case of a single-song playlist: under the old code, `songs[:-1]` would
have returned an empty list for any 1-song playlist, so this fix also
resolves that edge case, in addition to the general N-song case.

---

## 3. AI Usage

I used Claude throughout this project primarily for codebase navigation, 
hypothesis-checking, and designing reproduction steps — not for generating 
fixes outright.

**Codebase orientation:** I used Claude to help trace the route → service → 
model flow for the listening-streak feature before writing my codebase map, 
asking it to explain how `record_listening_event` and `update_listening_streak` 
connected. This helped me build an accurate data-flow description without 
just guessing from file names.

**Root cause investigation:** For each bug, I read the relevant service 
function myself first and formed an initial hypothesis, then used Claude to 
help me design `flask shell` scripts that would confirm or rule out that 
hypothesis with real data rather than just reading the code and assuming. 
For example, for Issue #2, my first instinct was that the `cutoff` 
comparison operator (`>=`) was wrong, but Claude asked me to verify the 
actual stored `tzinfo` value first, which revealed the real issue was a 
naive/aware datetime mismatch — a different root cause than my initial guess.

**Where I had to course-correct:** My first fix attempt for Issue #2 
(adding `timezone=True` to the column definition) seemed reasonable but 
didn't work — I verified this myself by re-running the reproduction test 
and getting the same `None` tzinfo result. This showed me SQLite doesn't 
support timezone-aware storage natively, so I had to fix the comparison 
logic in the service layer instead. I also caught a false positive during 
Issue #2 verification: an early test still returned `True` after my fix, 
which I traced back to leftover seeded data for that friend (a recent 
event unrelated to my test), not a failure of the fix itself — I confirmed 
this by inspecting all of that friend's events directly before re-running 
a clean test.

**What I verified independently:** For every fix, I re-ran the original 
reproduction script against the patched code and checked boundary cases 
(e.g., confirming a 1-hour-old event was still included after the Issue #2 
fix, and that same-day/multi-day-gap streak behavior was unaffected by the 
Issue #1 fix) rather than relying on Claude's explanation alone.
