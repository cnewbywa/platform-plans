# Application Plan: Social and Team Posting App (working title)

Nov 16, 2026 · [@cnewbywa](https://github.com/cnewbywa)

## Purpose and README positioning

The app is a hybrid of Twitter, Instagram and Slack: people post text, images and videos to their followers, to the public, to groups and inside organizations. It exists to test technologies, and it is built twice, once per architecture plan (Micronaut and Spring Boot), on the same domain.

- The README states in its first lines that this is a technology test project, links to both architecture variants and lists the technologies under test.

- The README does not describe the project as a portfolio or showcase.

- This plan covers the first scope only: accounts, following, groups, organizations, posts with media, simple replies, reactions, pinned posts, tags, search, direct messages, presence status, in-app notifications, blocking and reporting, account self-service, editing and removal, multi-factor authentication, an analytics page, and administration. Email notifications, trending tags and richer replies come in later iterations.

## Core concepts

A user has one personal account and can belong to any number of groups and organizations; every post is published to exactly one audience in one of these spaces.

![where posts can live · 7 audiences in 3 kinds of space](images/application-plan/media/image1.png)

where posts can live · 7 audiences in 3 kinds of space

Groups stand alone; organization groups exist inside an organization and only its members can join them.

## Visibility and posting rules

Every post has exactly one audience, chosen when it is written, and that audience decides who can read it.

| Audience                      | Who can read                                       | Who can post          | How access is granted                                                                                    |
|-------------------------------|----------------------------------------------------|-----------------------|----------------------------------------------------------------------------------------------------------|
| Public (public accounts only) | Everyone, including visitors who are not logged in | The author            | —                                                                                                        |
| Followers                     | The author's followers                             | The author            | Public account: one click to follow. Private account: follow request approved by the owner               |
| Public group                  | Any logged-in user                                 | Group members         | One click to join                                                                                        |
| Private group                 | Group members                                      | Group members         | Join request approved by a group admin, or added by an admin                                             |
| Organization feed             | Organization members                               | Organization members  | Invite only: an organization admin invites, the user accepts                                             |
| Public organization group     | All organization members                           | Members of that group | Any organization member joins with one click                                                             |
| Private organization group    | Members of that group                              | Members of that group | Join request approved by the group's admin, or added by an admin; only organization members can be in it |

- Accounts are public by default; a user can switch their account to private. A private account's own posts reach only its approved followers. In a group it belongs to, the group's audience decides who sees a post, whether the author's account is private or public.

- On a public account anyone can follow with one click, so "followers" is a lightweight audience there, not a private one.

- Private groups and private organization groups are listed with name and description so users can request to join; their posts are hidden from non-members.

- A post cannot change audience after it is published; moving it would mean a new post.

- When someone leaves a group or organization, is removed, or stops following, they immediately lose read access to its posts. Switching an account from public to private hides its public posts from non-followers.

- Media inherits the visibility of its post: public media can be served from a CDN cache; all other media is served only through short-lived signed URLs.

## Roles and permissions

Roles are relationships between a user and a space (group or organization), plus one global role for application admins.

| Role                | Scope                  | Can do                                                                                                                                                                                                                                                                                                                                 |
|---------------------|------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Visitor             | Not logged in          | Read public posts and public profiles                                                                                                                                                                                                                                                                                                  |
| User                | Own account            | Post publicly or to followers, follow others, approve or reject follow requests, remove followers, create groups, edit and remove own posts, pin up to 3 own posts to their profile, react to posts, see analytics for their own posts                                                                                                 |
| Follower            | Another user's profile | Read that user's followers-only posts                                                                                                                                                                                                                                                                                                  |
| Group member        | One group              | Read and post in the group, leave it                                                                                                                                                                                                                                                                                                   |
| Group admin         | One group              | Everything a member can, plus add and remove members, promote other admins, edit group details, approve join requests for a private group, remove any post in the group, pin up to 5 posts, see the group's analytics, delete the group                                                                                                |
| Organization member | One organization       | Read and post in the organization feed and the organization groups they belong to, join public organization groups and request to join private ones                                                                                                                                                                                    |
| Organization admin  | One organization       | Everything a member can, plus add and remove members, create organization groups and add their first members and admins, invite members, approve join requests for private organization groups, remove any post in the organization, pin up to 5 posts in the organization feed and in each of its groups, require MFA for all members |
| Application admin   | Whole application      | Manage all users (suspend, delete), groups and organizations; create organizations and invite their first admin; remove any post; appoint or replace admins of any space; reset a user's MFA                                                                                                                                           |

- Every group and organization always has at least one admin; the last admin cannot leave, or delete their account, without first appointing another admin or deleting the group. Organization groups have their own admins, appointed by the organization admin who creates the group; from then on they add and remove that group's members (all of whom must be organization members). An organization admin manages every organization group (creates and deletes it, appoints its admins) but reads a private group's posts only after joining it.

- Application admin actions are written to an audit log.

- A user can hold any combination of roles: an individual account, memberships in many groups and organizations, and admin rights in some of them.

## Posts: content, editing and removal

A post is text plus an ordered list of media attachments (images and videos), in any combination, published to one audience.

**Content**

- Text up to 256 characters (counted as Unicode characters, so emoji and å, ä, ö count as one), stored as plain text with simple formatting rules applied in the UI; links are detected, not stored as HTML.

- Up to 10 attachments per post or message (images up to 10 MB, videos up to 2 minutes), mixed images and videos, each with optional alt text for accessibility.

- Media is uploaded first, processed (resized images, transcoded videos, thumbnails), and then attached; a post can only be published once all its media is ready.

**Editing**

- Authors can edit text, alt text and attachments; the audience cannot change.

- An edited post shows an "edited" label with the time of the last edit.

- Previous versions are kept: visible only to the author and to the admins of the space (application admins for profile posts); other readers see only the label.

**Removal**

- Removing a post leaves a placeholder in its place: "Removed by the author" or "Removed by an admin", with the time.

- The content and media are deleted; only the placeholder metadata (ID, audience, author, timestamps, who removed it) remains.

- Personal-data erasure (GDPR) deletes the author's posts completely, including placeholders that name them.

<!-- -->

- Removal placeholders are kept for 30 days and then deleted completely.

**Replies (simplest version in phase one)**

- One level of replies under a post, shown oldest first with cursor pagination and a reply count on the post; no nested threads.

- Text only, up to 256 characters; no media in replies in phase one.

- Replies inherit the post's audience: whoever can read the post can read its replies. On profile posts any logged-in reader can reply; in groups and organizations only people who can post there can reply.

- Authors edit and remove their own replies with the same "edited" label and removal placeholder; the post's author and the space admins can remove any reply.

- Replies live in `post-service` and publish `reply-added`, `reply-edited` and `reply-removed`; personal-data erasure removes a person's replies.

- Later phases: threads, reactions on replies, media in replies, mentions.

**Reactions**

- Logged-in users react to posts with one reaction from a fixed set (👍 ❤️ 😂 😮 😢 🎉); choosing another replaces it, choosing the same one again removes it.

- Who can react follows the reply rule: any logged-in reader on profile posts; in groups and organizations only people who can post there.

- Posts show counts per reaction; the list of who reacted is visible to everyone who can read the post.

- Reactions live in `post-service` with denormalized counts on the post and publish `reaction-added` and `reaction-removed`; personal-data erasure removes a person's reactions.

- Phase one covers reactions on posts only; reactions on replies and messages come later.

**Pinned posts**

- A user can pin up to 3 of their own posts to the top of their profile.

- Each group and organization group can have up to 5 pinned posts, pinned by its admins; organization admins can also pin in the organization feed and in every group inside the organization (up to 5 each).

- Only posts from the same space can be pinned there; most recently pinned is shown first.

- Pinned posts keep their audience: a followers-only pinned post is shown only to followers.

- Removing a post unpins it automatically; pinning a sixth (or fourth) post asks which one to unpin.

- Pins live in `post-service` and publish `post-pinned` and `post-unpinned`.

**Tags**

- Authors add tags by writing hashtags in the post text (`#booklovers`, `#kesämökki`); they count toward the 256 characters, up to 10 tags per post.

- Tags are letters, digits and underscores in any script (so å, ä, ö work), compared case-insensitively and stored in lower case.

- Tags in a post are links: clicking one opens search results for that tag.

- Tags follow the post's audience: a tag page shows only the posts the viewer is allowed to read.

- Editing a post updates its tags; replies have no tags in phase one.

- Trending tags come in a later phase.

## Direct messages

Users can send private messages to each other; a message follows the same content rules as a post (up to 256 characters of text plus images and videos) but is visible only to the people in the conversation.

- **Conversations:** one-to-one and group conversations, both in phase one. A group conversation has a fixed maximum size (e.g. 32 participants); its creator can add and remove participants, and anyone can leave. New participants see messages from the moment they join.

- **Who can message whom:** if the recipient follows the sender, the message (or the invitation to a group conversation) arrives directly; otherwise it lands in the recipient's message requests, which they can accept or decline. Declining hides the conversation and stops further messages from that sender.

- **Private accounts:** only approved followers can send them direct messages or add them to group conversations.

- **Editing and removal:** same as posts: an "edited" label, and a "message removed" placeholder that all participants see.

- **Read receipts:** "seen" in one-to-one conversations and "seen by" with names in group conversations, stored as each participant's last-read position. Always on in phase one.

- **Typing indicators:** shown while a participant is typing; short-lived state kept in Valkey with a few seconds' expiry, never stored in the database. Always on in phase one.

- **Delivery:** typing indicators need real-time, so direct messages use Server-Sent Events through the BFF in phase one (new messages, edits, removals, read receipts, typing); feeds stay without real-time until a later iteration.

- **Privacy:**

  - Messages are stored encrypted at rest; end-to-end encryption is out of scope.

  - Application admins cannot read messages. When a participant reports a message, that message and up to 5 earlier messages in the conversation are copied into the report for the moderation queue; nothing else in the conversation is visible to moderators.

  - Reporting databases receive only counts (messages per day), never message content or participants.

  - app-mcp and reporting-mcp have no access to messages in the first scope.

  - Personal-data erasure removes the person's sent messages; the other participants see "message removed".

- **Service:** a new `messaging-service` owns conversations, participants, message requests, messages and read positions; it also publishes `participant-added` and `participant-removed`.

## Presence: online, away, offline

Every user has a presence state (online, away or offline) shown as a coloured dot on their avatar; the system sets it automatically, and users can override it by hand.

| State   | Indicator  | Set automatically when                                                          | Set manually             |
|---------|------------|---------------------------------------------------------------------------------|--------------------------|
| Online  | Green dot  | The app is open and the user has been active in the last 10 minutes             | Yes                      |
| Away    | Yellow dot | The app is open but idle for 10 minutes, or the tab or app is in the background | Yes                      |
| Offline | Grey dot   | No open app session for 2 minutes                                               | Yes, as "Appear offline" |

- **Manual override:** a status chosen by hand stays until the user switches back to "Automatic"; it applies on all their devices and is kept across logins. "Appear offline" lets a user keep using the app while others see them as offline.

- **Several devices:** online if any device is active, away if all are idle, offline if none is connected.

- **Where it shows:** avatars in direct messages, group conversation and member lists, and profiles. No "last seen" time in phase one.

- **Who can see it:** logged-in users who share a conversation, group or organization with the person, and their followers (approved followers only for private accounts). Visitors who are not logged in never see presence.

- **More states later:** the model allows adding states such as "Do not disturb" without changes to the indicators' design.

**How it works**

- Every logged-in browser keeps a Server-Sent Events connection to the BFF (the same one used for direct messages) and sends a heartbeat with an active or idle flag every 30 seconds.

- The messaging`-service` keeps presence in Valkey only, as keys that expire when heartbeats stop; nothing is written to a database, and presence never reaches the event stream or the reporting databases. The manual override is stored with the user's profile.

- State changes are sent through Valkey pub/sub to the BFF instances, which push them only to clients that are allowed to see that user and currently show them on screen (the client sends the list of users it is displaying).

- Personal-data erasure has nothing extra to delete, because no presence history is stored.

**Organization status (organizations only)**

Inside organizations, members can also set an availability status that colleagues see next to their name, on top of the presence dot.

| Status        | Icon        | Typical use                                |
|---------------|-------------|--------------------------------------------|
| Out of office | Briefcase   | Travelling, at an event, not working today |
| On vacation   | Palm tree   | Holiday                                    |
| Sick          | Thermometer | Sick leave                                 |

- **Set by the user only:** the member chooses the status and an optional end date ("until 24 Nov"); it clears itself at the end date or when the user removes it. Admins cannot set it for others.

- **Per organization:** a user in several organizations sets it separately in each, so a work status is not shown in a hobby organization.

- **Where it shows:** next to the name in the organization feed, organization groups and member lists, and as a banner in direct messages with colleagues from that organization ("On vacation until 24 Nov").

- **Who sees it:** members of that organization only; never on public profiles, in groups outside the organization or to visitors.

- **Privacy:** "Sick" reveals health information, so the status is always voluntary, has no required reason, is never sent to the event stream, reporting databases or analytics, and no history is kept: only the current status is stored.

- **Storage:** with the user's membership in `space-service`, so it is deleted with the membership and covered by personal-data erasure.

- More statuses can be added later from the same fixed list mechanism.

## Multi-factor authentication

Multi-factor authentication (MFA) is optional for individual users, required for members of organizations that turn it on, and always required for application admins; Keycloak handles all of it.

| Who                                                 | MFA                                             |
|-----------------------------------------------------|-------------------------------------------------|
| Users without an organization that requires it      | Optional; turned on in account settings         |
| Members of an organization whose admins require MFA | Required; enrolment is forced at the next login |
| Organization admins of such an organization         | Required (they are members too)                 |
| Application admins                                  | Always required                                 |

- **Methods:** authenticator-app codes (TOTP) and passkeys or security keys (WebAuthn), plus one-time recovery codes; no SMS.

- **Organization policy:** organization admins switch "Require MFA" on or off in `space-service`. The BFF enforces it with step-up authentication (below), and Keycloak asks the user to enrol a second factor if they have none. No Keycloak group or sync component is involved, so with the shared login the policy applies only in the app where the organization lives.

- **Existing sessions:** tokens carry how the user authenticated (`acr`/`amr` claims). When a user without an MFA session opens anything in an organization that requires MFA, the BFF triggers step-up authentication through Keycloak before the request continues.

- **Joining:** a user who accepts an invite to an organization that requires MFA must set it up before entering the organization.

- **Lost factors:** recovery codes first; otherwise an application admin resets the user's MFA, which is written to the audit log.

- **UI:** Keycloak's login and account pages (themed in English, Finnish and Swedish) handle enrolment, so the React app only links to them.

## Analytics page

A starter analytics page shows the top 10 most-reacted and top 10 most-viewed posts for a chosen period, for individual users (public or private accounts) about their own posts and for group admins about their group's posts; organizations get no analytics yet.

| Who                                | Sees analytics for                                                  |
|------------------------------------|---------------------------------------------------------------------|
| Any user                           | Their own posts (public and followers-only)                         |
| Group admin                        | All posts in the groups they administer (public and private groups) |
| Organizations, organization groups | Nothing in phase one                                                |

**Page content**

- Two ranked lists: top 10 posts by reactions (all reaction types combined, with the per-type split shown) and top 10 posts by views.

- Each entry shows a short text preview, the first media thumbnail, publish date and the count; removed posts show their placeholder.

- Period selector: all time, last 30 days, last 10 days, or a custom from–to date range; dates are interpreted in the user's time zone.

- Counts are the reactions and views that happened within the period, regardless of when the post was published.

**Views (new tracking)**

- A view is counted when a post has been at least half visible on screen for 1 second, once per viewer per post per 24 hours; logged-out visitors of public posts are counted per browser session.

- The browser sends view events in batches to the BFF, which publishes `post-viewed` to the event stream; views are not stored in the service databases and go straight to the reporting database.

- No one can see who viewed a post: only aggregated counts are stored for display, and viewer IDs are pseudonymized and used only to remove duplicates.

**How it is served**

- Reaction counts come through CDC and the reaction events; view counts from `post-viewed`; both land in ClickHouse (Micronaut plan) or Pinot (Spring Boot plan), with freshness of seconds to minutes.

- `reporting-service` adds two named reports to its metric catalog (`top-posts-by-reactions`, `top-posts-by-views`) with period parameters; it checks with OpenFGA that the caller owns the posts or administers the group.

- Post previews are fetched from `post-service` at display time, so visibility rules and removals always apply.

**Organization analytics (later phase, together with posting as the organization)**

Organizations get aggregate figures that help admins run the organization, not rankings of individual posts, because popularity rankings and view tracking among colleagues fit poorly in a workplace and touch workplace privacy rules (in Finland, the Act on the Protection of Privacy in Working Life).

- **Adoption:** active members per week, posts and replies per organization group, groups with no activity in the selected period.

- **Announcement reach:** for posts made as the organization, how many members have seen each announcement ("seen by 42 of 60 members"), shown only as a count; no list of who has or has not seen it.

- **No view tracking in organization spaces** until announcements arrive; then only organization announcements are tracked.

- Visible to organization admins only, with the same period selector as the user and group analytics.

## Authorization approach

Access depends on relationships (follows, memberships, admin roles) rather than on fixed roles, so authorization uses relationship-based access control with OpenFGA, an open-source authorization service modelled on Google's Zanzibar.

- **Keycloak** stays responsible for login and for the one global role, `app-admin`, which is a client role per app, so an admin of one app has no rights in another.

- **OpenFGA** stores relationships such as "user A follows user B (approved)", "user C is admin of group G", "group G belongs to organization O", and answers questions like "can user X read post P?" from a model that encodes the rules in the visibility and roles tables.

- Services keep their own data as the source of truth and write their own relationship changes to OpenFGA through their outbox, using a shared platform library (no separate sync service).

- Services call OpenFGA for single checks (open a post) and for list queries (which groups can this user see); feed and list queries also filter by audience IDs in the database, so lists stay fast.

- The OpenFGA model lives in the contracts repo with tests for every rule in this document; it is shared by both implementations and any later app, each loading it into its own store.

- Keycloak and OpenFGA run once, as a shared identity platform for every app (below), rather than inside each implementation; OpenFGA is still one more technology under test.

**Shared identity platform**

- Keycloak and OpenFGA are deployed once, from their own `identity` repo, and serve both implementations and any later app. No custom auth service is written: each app uses its framework's own security support and a thin OpenFGA client.

- One Keycloak realm for all apps, so one login works everywhere. Each app is its own client in the realm, with its own `app-admin` client role, redirect URIs and token-exchange settings.

- One OpenFGA server with a separate store per app, because each app has its own users' relationships, posts and spaces. Every store loads the same model from `contracts`.

- Each app keeps its own profiles: `account-service` creates a profile the first time someone signs in to that app, since the login may have been registered through another app; `user-registered` then means the person joined this app.

- Deleting has two levels. **Delete my account** in one app erases that app's data only, and the login stays for the other apps. **Delete everything** removes the login and the person's data in every app:

  - **Where:** every app's account settings link to Keycloak's account page, next to the app-only delete; the action there comes from the same Keycloak extension, because Keycloak's built-in Delete Account removes the login immediately, so it stays off.

  - **Grace period:** the same 14 days as in each app. The login is deactivated at once, the user can cancel by signing in, and only after the grace period does a Keycloak extension announce the deletion and remove the login.

  - **Delivery:** the extension sends the deletion through a webhook to every registered app's `account-service`. It keeps pending notifications in its own table and retries with backoff until every app confirms; each app runs its normal erasure, idempotently, so a repeated notification does no harm. A notification still unconfirmed after 24 hours alerts the operator.

- Custom code the platform needs is written as Keycloak extensions (plain Java against Keycloak's extension API) or as a small Go service, never in Micronaut or Spring, so neither side of the comparison owns shared infrastructure.

- Every app shares login brute-force protection, MFA enrolment, email verification and the themed login pages; Mailpit captures the platform's email until real sending exists.

## Service decomposition and key events

Both architecture plans use these domain services, each with its own database.

| \#  | Service              | Owns                                                                                                                                                                                                                                      | Main events published                                                                                                                                                                                      |
|-----|----------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 1   | account-service      | Profiles (handle, name, avatar, bio, language, time zone, public or private account, manual presence choice, account status), follows and follow requests, blocks, account deletion grace period, data download and erasure orchestration | `user-registered`, `profile-updated`, `account-visibility-changed`, `follow-requested`, `follow-approved`, `follow-removed`, `user-blocked`, `user-suspended`, `user-deleted`, `subject-erasure-requested` |
| 2   | space-service        | Groups, organizations, organization groups, memberships, admins, join requests, invitations, MFA policy, organization statuses                                                                                                            | `space-created`, `member-invited`, `member-added`, `member-removed`, `admin-granted`, `org-mfa-policy-changed`, `space-deleted`                                                                            |
| 3   | post-service         | Posts, replies, reactions, pins, tags, edit history, removal placeholders, and the feed timelines as a read model (can be split out later)                                                                                                | `post-published`, `post-edited`, `post-removed`, `post-pinned`, `post-unpinned`, `reply-added`, `reaction-added` and related                                                                               |
| 4   | messaging-service    | Conversations, participants, message requests, messages, read positions, typing indicators and presence (cache only)                                                                                                                      | `conversation-started`, `participant-added`, `participant-removed`, `message-sent`, `message-edited`, `message-removed` (IDs only, never content)                                                          |
| 5   | media-service        | Uploads, virus scanning, image and video processing (by shared Go workers, see below), renditions, signed access                                                                                                                          | `media-uploaded`, `media-ready`, `media-failed`, `media-deleted`                                                                                                                                           |
| 6   | search-service       | OpenSearch index, permission-aware search                                                                                                                                                                                                 | None (read model)                                                                                                                                                                                          |
| 7   | notification-service | In-app notifications                                                                                                                                                                                                                      | None                                                                                                                                                                                                       |
| 8   | moderation-service   | Reports, moderation queue, decisions                                                                                                                                                                                                      | `report-created`, `content-moderated`                                                                                                                                                                      |
| 9   | bff-service          | Browser login session, API proxy, real-time connection (messages, presence, notifications), view-event intake                                                                                                                             | `post-viewed`                                                                                                                                                                                              |
| 10  | reporting-service    | Analytics and reports from ClickHouse or Pinot                                                                                                                                                                                            | None                                                                                                                                                                                                       |
| 11  | app-mcp              | MCP tools for AI agents, built on the application APIs                                                                                                                                                                                    | None                                                                                                                                                                                                       |
| 12  | reporting-mcp        | Read-only MCP access to the reporting data                                                                                                                                                                                                | None                                                                                                                                                                                                       |

The list was consolidated from 17 to 12: profiles, follows and privacy orchestration are one account-service; presence lives in messaging-service; feeds start inside post-service; and each service writes its own relationship changes to OpenFGA through a shared platform library instead of a separate sync service. Services can be split again later because events and API contracts stay the same. The phase-two `assistant-service` would be the 13th.

**Languages.** All 12 services are Java (Micronaut in one implementation, Spring Boot in the other), so the framework comparison stays clean. The one exception is media processing: the workers that resize images and transcode videos with FFmpeg and libvips are written in **Go** and shared by both implementations, while the media-service API (uploads, signed links, metadata) stays in Java. The workers consume `media-uploaded`, publish `media-ready` or `media-failed`, and follow the same observability, health-check and container conventions as the Java services. Because one implementation uses Kafka and the other Pulsar, the workers reach the broker through a small messaging interface with a Kafka adapter and a Pulsar adapter, chosen by configuration; both adapters are built and tested in phase 3, so the Spring Boot implementation needs no change to the workers. Python is an option for the phase-two assistant (see that section).

**Reporting examples** (ClickHouse or Pinot): posts per day by audience type, active users, group and organization growth, media volume, edit and removal rates, reactions by type.

**MCP examples:** app-mcp tools such as `list_my_groups`, `get_group_feed`, `create_post` (behind the write scope); reporting-mcp answers questions like "which public groups grew fastest this month?"

## Impact on the architecture plans

The app adds media handling, feeds and authorization to both architecture plans; these changes go into both docs once this plan is agreed.

| Area             | Addition                                                                                                                                                                 | Local                                   | AWS                                                       |
|------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------|-----------------------------------------------------------|
| Object storage   | Originals and renditions of images and videos; uploads go directly from the browser with pre-signed URLs                                                                 | SeaweedFS                               | S3 (EU region, versioning, lifecycle rules)               |
| Media processing | Image resizing and format conversion; video transcoding to HLS with thumbnails, run by Go worker pods (shared by both implementations) consuming `media-uploaded` events | FFmpeg and libvips in worker containers | Same workers on EKS (or AWS Elemental MediaConvert later) |
| Media delivery   | Public media cached at the edge; private media through short-lived signed URLs                                                                                           | nginx / direct                          | CloudFront with signed URLs or cookies                    |
| Upload safety    | File type and size checks, malware scanning before processing                                                                                                            | ClamAV container                        | ClamAV workers or a managed scanning service              |
| Feeds            | Timelines built from events (fan-out on write to followers and members; very large audiences read on demand)                                                             | Valkey + service database               | ElastiCache for Valkey                                    |
| Authorization    | OpenFGA with its own Postgres database, in the shared identity platform                                                                                                  | Container                               | EKS + RDS                                                 |

- **Personal data removal** gains media: erasure deletes originals and renditions in object storage and invalidates CDN caches.

- **Reconciliation** gains a check that every post's media exists in object storage.

- **Backups** gain object storage (versioning plus replication to the backup account within the EU).

- **Real-time updates** (new posts appearing without reload, Slack-style) are used for direct messages and presence in phase one (new messages, read receipts, typing indicators, online status) and extended to feeds in a later iteration: events are pushed to open conversations and feeds over Server-Sent Events (or WebSockets) through the BFF, driven by post events. With several BFF instances, a fan-out channel (Valkey pub/sub) delivers each event to the instance holding the user's connection.

## Search

Search covers posts (text and tags), people and groups, and only ever returns what the person searching is allowed to see.

| Searchable      | Signed out                             | Signed in                                                                                           |
|-----------------|----------------------------------------|-----------------------------------------------------------------------------------------------------|
| Posts and tags  | Public posts                           | Public posts, followers-only posts of accounts they follow, posts in their groups and organizations |
| People          | Public profiles (handle, display name) | All profiles, including private accounts (name only; their posts stay hidden)                       |
| Groups          | Public groups                          | Public and private groups (name and description) and groups inside their organizations              |
| Organizations   | Not listed                             | Only organizations they belong to                                                                   |
| Direct messages | No                                     | Not searchable in phase one                                                                         |

**Experience**

- A search box in the header; results are split into Posts, People and Groups, newest posts first, with cursor pagination as the user scrolls.

- Search for a tag with `#tag` or by clicking a tag in a post.

- Matching works across English, Finnish and Swedish: word stems (so "kirjat" finds "kirja"), accents and case are handled, and partial words match as you type for people and groups.

**How it works**

- A new `search-service` with OpenSearch (Apache 2.0) as the search engine — another technology under test.

- The index is a read model built from events (`post-published`, `post-edited`, `post-removed`, `profile-updated`, `space-created` and others); on each event the service fetches the current content through the owning service's API.

- Every indexed post carries its audience (public, followers of an author, a group or an organization). At query time `search-service` builds a filter from the spaces the user belongs to and the accounts they follow (from OpenFGA and the social graph), so results never include posts the user cannot read.

- Each text field is indexed with English, Finnish and Swedish analyzers.

- Removed posts, erased users and deleted groups are removed from the index; the index can always be rebuilt from the services, and reconciliation compares document counts with the source.

- Architecture impact: OpenSearch joins both architecture plans (OpenSearch operator in Kubernetes, Amazon OpenSearch Service on AWS in the EU region), with snapshots to object storage.

## Notifications

Phase one has in-app notifications only, shown under a bell in the header with an unread count and delivered over the existing real-time connection; email notifications come in a later phase.

| Notification                                    | Goes to                          |
|-------------------------------------------------|----------------------------------|
| Follow request, follow approved                 | The account owner, the requester |
| Group join request, request approved            | Group admins, the requester      |
| Organization invite                             | The invited user                 |
| Message request                                 | The recipient                    |
| Reply to your post                              | The post's author                |
| Your post or reply was removed, with the reason | The author                       |
| Outcome of your report                          | The reporter                     |

- Actionable notifications (requests, invites) can be accepted or declined directly from the list.

- Mark as read, mark all as read; notifications are kept for 90 days. No per-user notification settings in phase one.

- Reactions do not create notifications in phase one, to avoid noise.

- A new `notification-service` builds notifications from events; personal-data erasure deletes a person's notifications.

## Blocking and reporting

Users can block other users and report content; reports reach a moderation queue so admins can act, which the EU Digital Services Act expects of a service that hosts public content.

**Blocking**

- Blocking removes follows in both directions, cancels pending requests, and stops direct messages and group-conversation invitations between the two.

- The blocked user can no longer see the blocker's profile or posts while signed in; the blocker no longer sees the blocked user's content. In shared groups and organizations, posts from a blocked user are collapsed ("Post from a blocked user").

- The blocked user is not notified. Blocks are relationships in OpenFGA, so every visibility check respects them.

**Reporting**

- Posts, replies, direct messages and users can be reported with a reason (spam, harassment, illegal content, other) and an optional comment.

- Reports about content in a group or organization go to that space's admins and to application admins; everything else goes to application admins. A reported direct message is shared with application admins as an exception to message privacy, only the reported messages.

- Moderators can dismiss the report, remove the content (the author sees the reason, as the Digital Services Act requires), or suspend the user (application admins only).

- The reporter is told the outcome; every moderation action is written to the audit log.

- A new `moderation-service` owns reports, the queue and decisions.

## Account self-service

Users can manage their own account lifecycle without contacting an admin, covering the GDPR rights to erasure and access.

- **Registration and login** through Keycloak: email verification, password reset, MFA as described above. No email is actually sent in phase one: Keycloak's verification and password-reset emails are captured by Mailpit, a web inbox, in local and test environments. Real email delivery comes in a later phase together with email notifications.

- **Delete my account:** confirmed with the password (and MFA if enabled). The account is deactivated immediately and erased after a 14-day grace period in which the user can cancel by signing in; erasure uses the existing erasure workflow. This removes the account from this app only; the shared login stays for any other app.

- **Download my data:** the user requests a copy; `account-service` asks each service for that user's data (the same fan-out as erasure), builds a ZIP of JSON files and media, and offers a download link valid for 7 days. Ready within minutes in practice, always within GDPR's one month.

## Abuse protection

Fixed limits in phase one protect the app from spam and brute-force attacks; the numbers are starting values to tune.

| Action                    | Limit per user            |
|---------------------------|---------------------------|
| Posts                     | 30 per hour               |
| Replies                   | 60 per hour               |
| Direct messages           | 100 per hour              |
| Follows and join requests | 50 per hour               |
| Media uploads             | 200 MB per day            |
| Registrations             | 5 per IP address per hour |

- Accounts younger than 24 hours get half these limits.

- Login brute-force protection and temporary lockouts through Keycloak.

- Counters live in Valkey, shared by all service instances; exceeding a limit returns HTTP 429 with a retry time, which the UI shows in plain language.

## Accessibility

The UI targets WCAG 2.2 level AA from the start.

- Full keyboard navigation with visible focus; correct focus handling in dialogs, the composer and the slide-out menu.

- Screen-reader support: semantic HTML, labels on every control, new real-time content announced politely (`aria-live`) without stealing focus.

- Alt text prompted for every image (already part of posts); captions for videos in a later phase.

- Sufficient contrast in all themes; the presence dots and organization statuses also use shapes or icons, not only colour.

- Respects reduced-motion settings; axe checks run in unit and Playwright tests in CI.

## Demo data

A seed job fills a fresh environment with realistic sample content, so the app can be explored right after it starts.

- Synthetic users (no real people), public and private accounts, follows, public and private groups, one organization with groups and statuses, posts with images and short videos, replies, reactions, tags and direct messages, in English, Finnish and Swedish.

- Runs automatically with Docker Compose and in the AWS test environment; never in prod.

- Idempotent: running it again does not duplicate data; a reset command clears and reseeds.

- Includes a few demo accounts with different roles (regular user, group admin, organization admin, application admin). Locally they use fixed, documented passwords. On aws-test their passwords and the application admin's MFA secret are generated fresh each time the environment is created and never committed (see the DevOps plan's secrets rules).

## UI structure

The UI has a header, a left sidebar for navigation (Slack-style), a main feed area with tabs (Twitter/Instagram-style) and a footer.

| Area         | Signed out                                                    | Signed in                                                                                                                                                                                                                  |
|--------------|---------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Header       | App name; search box (public content only); Sign in, Register | App name; search box; New post button; notification bell with unread count; avatar with presence dot opening a menu: presence status, language (EN/FI/SV), account and MFA settings (Keycloak pages), analytics, sign out  |
| Left sidebar | Hidden; public posts only                                     | Organization switcher (none = personal view); Feeds; Groups (lock icon for private, unread markers, "Join or create group"); Direct messages (presence dots, unread counts, message requests); Admin entry for admins only |
| Main area    | Public posts                                                  | Tabs (see below), post composer with audience choice at the top, then the feed                                                                                                                                             |
| Footer       | About, Privacy policy, Terms, language selector, copyright    | Same                                                                                                                                                                                                                       |

**Feed tabs**

| Context               | Tabs in phase one                                                                                                                                                                | Notes                                                  |
|-----------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------|
| Personal view         | **All** (everything the user can see: public posts, followers-only posts of accounts they follow, posts in their groups) and **Followed** (only accounts and groups they follow) | **For you** (recommended posts) comes in a later phase |
| Organization selected | **All** only (organization feed plus the organization groups they belong to), so the tab row is hidden                                                                           | No Followed tab in organizations                       |
| Inside a group        | The group's posts, with pinned posts on top                                                                                                                                      | No tabs                                                |
| Profile page          | Posts, Replies, Media, with pinned posts on top                                                                                                                                  |                                                        |

- When an organization is selected, the sidebar shows the organization feed, its groups and members' statuses (out of office, on vacation, sick).

- Mobile: the sidebar becomes a slide-out menu; the composer opens full screen.

- Phase two reserves a right-hand panel (or floating button) for the in-app assistant.

- **For you (later phase):** a ranked feed built from reactions, views and follows in the reporting database, which is itself a technology to test (ranking or embeddings).

## Phase two: in-app assistant

A small helper in the UI lets users do simple tasks by typing commands ("set me as away", "post 'Hello' to Book Club"); it is planned for phase two, after app-mcp works.

- **Design:** a new `assistant-service` combines a language model with an MCP client that calls the existing app-mcp tools, using the user's own permissions through token exchange. The assistant never calls domain services directly.

- **Model:** a small open model (around 3B parameters) served locally, behind a configurable endpoint, so a larger local model (around 8B) or a hosted model can be compared without other changes. Served with Ollama, llama.cpp or vLLM. Language decided when phase two starts: Python (strongest model and evaluation tooling, official MCP SDK, one service shared by both implementations) is the leading option; Java with Spring AI or LangChain4j is the alternative.

- **Scope at start:** a short list of action tools (set presence or organization status, create a post, list my groups). The assistant does not read posts or messages, which limits exposure to prompt injection.

- **Confirmation:** every action that writes is shown as a confirmation card ("Post this to Book Club? Post / Cancel") before it runs.

- **Languages:** commands in English, Finnish and Swedish are part of the test set, because small models are weaker in Finnish and Swedish.

- **UI:** a chat panel in the React app.

- **Quality:** a set of test commands with expected tool calls, in all three languages, runs in CI.

- **Hosting:** runs on CPU locally; on AWS it needs GPU instances, scaled to zero when unused, or it stays local-only.

- **Alternative to compare later:** running the model in the browser with WebGPU (e.g. WebLLM): no server cost and data stays on the device, but a large first download and limited device support.

## Assumptions and open questions

Decisions made during planning, and the questions still open.

**Decided**

- **Phase one keeps settings to a minimum:** users choose only public or private account, language, time zone and whether to use MFA; organizations have one setting, "Require MFA"; everything else (limits, read receipts, typing indicators, notification behaviour) is a fixed default.

- Accounts and groups are public by default: one click to follow or join. Private accounts and private groups need approval from the account owner or a group admin.

- Private accounts post to followers only on their own profile and cannot post publicly there; in groups they belong to, the group's rules apply.

- Organizations are invite only, and the invited user must accept. Groups inside an organization are either public within the organization or private (approval or invite).

- Only organization admins create organization groups; they add the first members and appoint the group's admins, who then manage the group's membership.

- Group and organization admins can remove any post or reply in their space.

- Posts appear under the person's name in phase one; posting as an organization will be added in a later phase.

- Edit history is visible only to the author and the space's admins; other readers see the "edited" label.

- Removal placeholders are deleted completely after 30 days.

- Simple one-level replies, reactions on posts (one per user from a fixed set) and pinned posts (3 on a profile, 5 per group or organization space, pinned by admins) are part of phase one.

- Direct messages, including group conversations, read receipts and typing indicators, are part of phase one; messages from people you don't follow arrive as message requests.

- Text is limited to 256 characters; posts and messages take up to 10 attachments (images up to 10 MB, videos up to 2 minutes).

- Real-time updates are used for direct messages and presence in phase one; feeds get them in a later iteration.

<!-- -->

- A starter analytics page (top 10 posts by reactions and by views, for a chosen period) is part of phase one for individual users and group admins; organizations get adoption and announcement-reach analytics in a later phase, together with posting as the organization.

<!-- -->

- Users have three presence states (online, away, offline), set automatically and changeable by hand, including "Appear offline"; presence is never stored as history.

<!-- -->

- Organization members can set a status per organization (out of office, on vacation, sick) with an optional end date; it is visible only within that organization and no history is kept.

<!-- -->

- Tags (hashtags in post text, up to 10 per post) and search across posts, tags, people and groups are part of phase one; search uses OpenSearch and never returns content the user cannot read.

<!-- -->

- Phase one also includes in-app notifications (email later), blocking and reporting with a moderation queue, account deletion and data download, fixed rate limits, WCAG 2.2 AA accessibility and a demo-data seed job.

- **Registration:** personal accounts register themselves, with email verification, the fixed rate limits, malware scanning of uploads, and reporting with the moderation queue; automated image and video moderation can be added later if abuse appears. Until real email sending exists, self-registration is on only locally, where Mailpit's inbox is the developer's own. On aws-test, Keycloak self-registration is off: accounts come from the demo-data seed job or are created by the application admin, and Mailpit is reachable only by port-forward, never from outside the cluster. Organizations need an invite: only the application admin creates an organization and invites its first admin, and people join an organization only by invite. An invite sent to an email address without an account lets that person register through the invite link. Until the admin area arrives in phase 4, organizations are created through an admin-only space-service endpoint, called with `task org:create`.

**Still open**

- [ ] **Working title:** a name for the app and the repositories.
