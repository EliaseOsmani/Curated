# Plan: Groups & Social

Status: planned, not started. Drafted 2026-12-09.

Friends create groups and share music in them: playlists, songs on repeat, and what they're listening to right now. It must work for people on **any** music service, not only Apple Music.

## Decisions

| Topic | Decision |
|---|---|
| Services | Works with any service. A Curated account is separate from the user's music service. |
| Sign-in | Sign in with Apple, Google, and email. **No phone sign-in.** |
| Platforms | iOS first. Android and web are planned, so the backend must be platform-neutral. |
| Backend | Firebase: Auth, Firestore, Cloud Functions, Cloud Messaging, Storage, Hosting. |
| Posting | Anyone can post by pasting a link or searching. Apple Music (and Spotify, if re-enabled) also fills posts in automatically. |
| Groups | Small (up to ~20 people). Everyone is equal except the creator, who approves requests, removes members, and deletes the group. |
| Joining | An invite **sent by the creator** adds the person once they accept, with no approval step. Every other way in (invite link, a request found by username search, an invite from a non-creator member) creates a **join request** the creator approves or denies. |
| Ownership | If the creator leaves or deletes their account, ownership passes to the member who has been in the group longest. If no members remain, the group is deleted. |
| Multiple groups | Yes. Plus one combined feed across all groups. |
| Friends | A friends list separate from groups. |
| Playlists | Shared as a **snapshot**: the track list at the moment of sharing, saved in a neutral format. Sources: Apple Music, playlists **built inside Curated**, and **imported** playlists. |
| On Repeat | A section on the profile. Filled automatically for Apple Music, edited by hand for other services. |
| Now Listening | A live status that expires, and can optionally be posted to the feed with a caption. |
| Interactions | Captions, emoji reactions, comments, and "save to my library". |
| Playback | Preview inside Curated, plus an "Open in [your service]" button. |
| Push | Join requests, new posts, reactions/comments, and friend requests/invites. Each can be turned on or off. |
| Privacy | Each user chooses who sees their profile and On Repeat: friends and group-mates, or everyone. |
| Retune ties | "Share to group" after saving a retuned playlist. "Retune" a playlist a friend shared. |

## Cross-service songs

API support differs a lot between services, and that shapes the whole design:

| Service | Read playlists/songs | On Repeat | Now Listening |
|---|---|---|---|
| Apple Music | Yes, through MusicKit | Yes, through the heavy-rotation endpoint | Only when playing in the Apple Music app |
| Spotify | API exists, but is limited to 25 allowlisted users without Extended Quota | Same limit | Same limit |
| Amazon Music, Pandora, others | No public API | No | No |

**`SharedTrack`** is the neutral song format, so a post isn't tied to one service:

```
SharedTrack
  isrc            // industry recording code, the key that matches songs across services
  title, artist, album, artworkURL, durationMs, previewURL
  links           // { appleMusic, spotify, youtubeMusic, amazonMusic, tidal, ... }
  sourceService
```

`Song` already has `isrc` and `catalogID` (`Curated/Song.swift`), so converting between the two is simple.

The `resolveTrack` Cloud Function works out which song a user means:
- **From a link:** Odesli (song.link) maps the URL to every service, then the Apple Music catalog API, using a server-side developer token, adds the ISRC and preview.
- **From a search:** the Apple Music catalog API, called server-side, so it works for users without Apple Music.
- Results are cached in `tracks/{isrc}`.

Odesli handles **single songs only, not playlists**. That's why importing playlists needs its own approach (below).

## Building and importing playlists

**Build in Curated (v1).** A "Curated playlist" is a list of `SharedTrack`s that the user adds by search or by pasting links. It lives in Firestore, so the user can share it to groups, edit it, and save it to their own service when the service has an API.

**Import (v2).** The goal is to make it easy for users without Apple Music:
1. **Paste a playlist link.** Supported where an API allows it. A Spotify public playlist might be readable server-side with client credentials, but **check this against Spotify's current dev-mode limits** before promising it. YouTube Music playlists are a possible later addition.
2. **Screenshot import.** The user takes screenshots of a playlist in any app. On-device text recognition (the Vision framework) reads the titles and artists, and each line is matched through catalog search. This works for Amazon, Pandora, and anything else.
3. **Paste text or upload a CSV.** "Artist – Title" lines, or the CSV exports that playlist-transfer tools produce, are matched the same way.

Every import ends on a **review screen**. It shows matched, uncertain, and unmatched tracks, and the user can fix each one before saving. Matching is never perfect, so this step is required.

## Data model (Firestore)

```
users/{uid}               username, displayName, photoURL, connectedServices[],
                          privacy {profile, onRepeat}, notificationPrefs {...},
                          fcmTokens[], onRepeat[] (SharedTrack)
usernames/{name}          -> uid                     (keeps usernames unique)
friendships/{uidA_uidB}   status: pending | accepted, requestedBy
curatedPlaylists/{id}     ownerId, name, tracks[] (SharedTrack), source: built | imported
groups/{gid}              name, ownerId, memberIds[], createdAt
  members/{uid}           joinedAt                  (decides who inherits ownership)
  invites/{uid}           invitedBy (creator only), status    -> accepting joins directly
  joinRequests/{uid}      via: link | username | memberInvite, invitedBy?, status
  posts/{pid}             authorId, groupId, type: song | playlist | nowListening,
                          caption, track | playlistSnapshot, reactionCounts, commentCount, createdAt
    reactions/{uid}       emoji
    comments/{cid}        authorId, text, createdAt
tracks/{isrc}             cached SharedTrack
presence/{uid}            nowListening (SharedTrack), expiresAt
reports/{id}              reporterId, target (post | comment | user), reason
```

- **Combined feed:** one query across all groups' posts, filtered to the user's groups. Firestore allows up to 30 groups in that filter, which is fine for now.
- **Security rules:** only members can read a group and its posts. Members can't change `memberIds` directly; Cloud Functions change membership. Only the owner can decide join requests. Only the creator can write to `invites`.

## Cloud Functions

| Function | Trigger | Job |
|---|---|---|
| `resolveTrack` | Called by the app | Turn a link or search into a `SharedTrack`, using the cache. |
| `searchCatalog` | Called by the app | Search the catalog for users without Apple Music. |
| `importPlaylist` | Called by the app | Import from a link (v2). |
| `acceptInvite` | Called by the app | Check the invite came from the creator, then add the member and set `joinedAt`. |
| `decideJoinRequest` | Called by the app (owner only) | Approve (add member) or deny a request. |
| `leaveGroup` / `onUserDeleted` | App call, or account deleted | Remove the member. If they were the owner, pass ownership to the member with the earliest `joinedAt`. If nobody remains, delete the group. |
| `notify` | Firestore writes | Send push notifications, checking each recipient's `notificationPrefs`. |
| `expirePresence` | Scheduled | Clear expired Now Listening statuses. |

## iOS changes

- **Account.** Sign-in is separate from music-service connection. Don't change `boot()` or `completeOnboarding()` (see CLAUDE.md). Ask for a Curated account the first time someone opens a social tab, so retuning still works without an account. `AppStateManager` gets an `account` state alongside `connectedService`. Firebase Auth restores the session from the device, so this needs no network call at launch.
- **Feed tab.** Replaces `ComingSoonView` in `NavigationStack.swift`. It holds the combined feed, a "listening now" strip, the groups list, group detail (with members and the owner's request queue), and the composer (paste a link, search, pick from Apple Music, or pick a Curated playlist).
- **Notifications tab.** Replaces the other `ComingSoonView`. Shows join requests (owner), invites, friend requests, and activity.
- **Profile.** Adds username, avatar, friends, privacy, notification toggles, On Repeat, blocked users, and **account deletion**.
- **Curated playlists.** A builder screen and a list. Later, the import flows and their review screen.
- **Share after save.** When `SaveRetunedPlaylistView` saves successfully, it offers a group picker and posts a playlist snapshot.
- **Retune a shared playlist.** A new kind of `PlaylistSelection` with a `shared:` prefix on `playlistID`, following the `spotify:` convention. `SessionSetupView` turns the snapshot's ISRCs into catalog songs on the user's service, then the swipe flow runs unchanged. `SessionRecord` keeps one record per `playlistID` as it does now.
- **Playback.** Reuse `AudioPreviewPlayer` for previews. "Open in..." uses `SharedTrack.links` for the user's connected service.
- **Invite links.** Universal links with the Associated Domains entitlement, plus a web fallback page on Firebase Hosting that shows the group and links to the store. Don't use Firebase Dynamic Links; it was shut down in 2025.
- **Dependency.** `firebase-ios-sdk` through Swift Package Manager, the app's first third-party dependency. Network and Firestore code must opt out of the main actor explicitly, because `SWIFT_DEFAULT_ACTOR_ISOLATION = MainActor`.

## App Store requirements (must ship in v1)

- **Guideline 1.2 (user-generated content):** users can report posts, comments, and users, and block users. Objectionable content is filtered, and published contact info is provided.
- **Guideline 5.1.1(v):** account deletion inside the app.
- **Sign in with Apple** must be offered, because Google sign-in is offered.
- Update the privacy labels and age rating.

## Phases

### v1: Core loop
1. Set up the Firebase project, add the SDK, and write security rules (with Emulator Suite tests).
2. Accounts: Apple, Google, and email sign-in; choosing a username; avatar; account deletion.
3. Groups: create, creator invites (direct add), invite links and join requests, owner approval, leave, ownership transfer.
4. `SharedTrack` resolution: `resolveTrack` and `searchCatalog`, plus the composer.
5. Curated playlists: build from search and links.
6. Posts: songs and playlist snapshots (from Apple Music or Curated playlists), captions, reactions, and the combined feed.
7. Playback: inline preview and "Open in...".
8. Share after save.
9. Reporting, blocking, and the owner removing posts.

### v2: Social depth
- Friends list and friend requests.
- Comments.
- Push notifications, with a setting for each type.
- Privacy settings.
- Playlist import: link, screenshot, text/CSV, and the review screen.
- Retune a shared playlist.

### v3: Listening signals
- On Repeat on the profile (filled from Apple Music heavy rotation, edited by hand for others).
- Now Listening as a status and as a post.

## Open items
- Check whether Spotify public playlists can be read with client credentials under current dev-mode rules, before building link import.
- Odesli rate limits and API key, plus Apple Music developer-token creation inside Cloud Functions.
- If the 30-group feed limit is ever reached, switch to writing posts into each member's feed (fan-out on write).
- Contact-based friend discovery was dropped along with phone sign-in. Email-based matching could replace it later.
