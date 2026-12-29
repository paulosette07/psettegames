# TikTok for Developers — App Submission Guide (PSetteGames)

Use this guide when configuring and submitting the **PSetteGames** app on the TikTok for Developers Portal (`developers.tiktok.com`).

---

## 1. Products to Add (ONLY these 2)

Do **not** add unused products (do NOT add Share Kit, Webhooks, Data Portability API, or Local Service API).

1. **Login Kit** *(add first — required to unlock Content Posting API)*
   - Platform: **Web**
   - Redirect URI (local Postiz): `https://redirectmeto.com/http://localhost:5000/integrations/social/tiktok`
2. **Content Posting API**
   - Enable **Direct Post**

---

## 2. Scopes to Add (ONLY these 6 — exact match with Postiz `tiktok.provider.js`)

| Scope | Product / Category | Purpose in PSetteGames / Postiz |
| --- | --- | --- |
| `user.info.basic` | Login Kit (included) | Authenticates the creator via OAuth 2.0 and displays their TikTok display name and avatar inside the publishing studio. |
| `user.info.profile` | User Info | Retrieves profile metadata (username/handle, profile link, bio/verified status) to identify the connected channel. |
| `user.info.stats` | User Info | Displays channel-level statistics (follower count, likes, video count) in the creator's analytics dashboard. |
| `video.list` | Video | Lists the creator's existing TikTok videos and basic engagement metrics in the publishing dashboard to avoid duplicate posts and track published videos. |
| `video.upload` | Content Posting API | Uploads user-approved short-form gaming videos as drafts to the creator's TikTok Inbox for review before posting. |
| `video.publish` | Content Posting API (Direct Post) | Publishes or schedules user-approved short-form gaming videos directly to the creator's TikTok account with explicit privacy, comment, duet, and stitch settings. |

---

## 3. Website & Legal URLs

- **Web/Desktop URL**: `https://paulosette07.github.io/psettegames/`
- **Terms of Service URL**: `https://paulosette07.github.io/psettegames/terms.html`
- **Privacy Policy URL**: `https://paulosette07.github.io/psettegames/privacy.html`

---

## 4. Text to Paste in "Required information for app submission"

Copy and paste the text below directly into the **"Explain how each product and scope works within your app or website"** field on TikTok for Developers:

```text
PSetteGames is a creator-operated audiovisual production and content-publishing web application (website: https://paulosette07.github.io/psettegames/) used by our channel owner to manage, schedule, and publish original vertical gaming short-form videos to our authorized TikTok account.

How each selected product and scope works within our application:

1. Login Kit
- Scope `user.info.basic`: Allows the creator to securely sign in and connect their TikTok account via TikTok's official OAuth 2.0 authorization flow. Once authorized, the app displays the connected account's display name and avatar in the channel manager so the user can confirm which account is linked.

2. User Info & Video Scopes (Channel Identification & Dashboard)
- Scope `user.info.profile`: Reads the connected creator's profile handle and profile metadata so the user can clearly distinguish their linked TikTok channel before scheduling or posting content.
- Scope `user.info.stats`: Displays the creator's high-level channel statistics (followers, likes, and total video count) inside the studio's analytics overview.
- Scope `video.list`: Fetches the creator's recent published TikTok videos into the studio dashboard so the creator can verify published posts, view basic post status, and avoid duplicate uploads.

3. Content Posting API (Direct Post & Upload to Inbox)
- Scope `video.upload`: Enables the creator to upload newly rendered vertical gaming videos (MP4, 9:16) directly to their TikTok Inbox as drafts when they prefer to make final edits or add native music inside the TikTok mobile app prior to publishing.
- Scope `video.publish`: Enables Direct Post publishing of user-approved videos from our studio directly to the creator's TikTok profile. Before every post is submitted, the UI queries Creator Info, displays the creator's nickname, and requires the user to explicitly review and configure the video caption, privacy level (e.g., SELF_ONLY, MUTUAL_FOLLOW_FRIENDS, FOLLOWER_OF_CREATOR, PUBLIC_TO_EVERYONE), and interaction toggles (Allow Comment, Allow Duet, Allow Stitch) as well as commercial/AI disclosure options before clicking Publish.

No content is ever posted automatically without explicit user configuration and confirmation. All OAuth tokens are stored securely on the operator's private environment and users can disconnect/revoke access at any time.
```
