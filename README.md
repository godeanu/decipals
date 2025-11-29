# Decipals - Daily Social Music Discovery

[![React Native](https://img.shields.io/badge/React%20Native-0.76-blue.svg)](https://reactnative.dev/)
[![Node.js](https://img.shields.io/badge/Node.js-18.x-green.svg)](https://nodejs.org/)
[![Azure](https://img.shields.io/badge/Azure-Cloud%20Platform-blue.svg)](https://azure.microsoft.com/)
[![Spotify](https://img.shields.io/badge/Spotify-Web%20API-1DB954.svg)](https://developer.spotify.com/)



A social mobile application that encourages daily music discovery. Users share one song per day, with the feed locked until they participate, creating an engaging social experience. Built with React Native on the client and a Node/Express API hosted in Azure App Service, Decipals stores data in Azure Database for PostgreSQL and profile images in Azure Blob Storage. CI/CD is managed via GitHub Actions for seamless deployment.

This is a copy repo just for the purpose of showcasing the main features and architecture of the app.

## App Concept & Core Features
**Decipals** revolves around a single, playful rule: *share one track today to unlock your friends' posts*.
This constraint turns music discovery into a daily, shared ritual instead of an endless scroll.

| Area | Details |
|------|---------|
| **Daily feed-lock** | The feed resets at midnight. Until you post, the feed is locked and you can only see the theme of the day. After posting, the feed unlocks to show friends' posts. |
| **Themes** | An optional admin-scheduled prompt - e.g. “90s Guilty Pleasure” or "Last Track on a Debut Album” - shows on the lock screen - keeps things diversified |
| **Song post flow** | Search Spotify - pick track - add a note (optional) - **POST**. A successful `/daily-post` response immediately flips `feedLocked = false` on the client. |
| **Social layer** | Likes, threaded comments, friend requests, profile viewing, top-tracks carousel. Push notifications fire for every social event. |
| **Profiles** | Profile pictures, custom username, display up to top 10 most listened tracks on Spotify that month, past posts with “hide from profile” toggle. |

---

## Technical Highlights
| Tier | Key points |
|------|------------|
| **Mobile** | React Native, Context API (Auth, Feed, Notification), React Navigation (auth - feed-lock - main tabs). APNs token-based push for iOS. |
| **Backend** | Node + Express, node-cron, JWT auth, Multer for images, `@azure/storage-blob` SDK for uploads. |
| **Database** | Azure Database for PostgreSQL – Flexible Server |
| **Storage** | Azure Blob container `profile/` with public-read images (`profile/<userId>/<timestamp>.jpg`). |
| **Security** | All cloud resources sit on a private VNet; only the App Service HTTPS endpoint is public. Postgres uses a private endpoint; SSH access allowed only from a locked-down jump-box VM. |
| **App Security** | JWT auth with refresh tokens, OAuth 2.0 for Spotify, CORS configured for API security, input validation to prevent SQL injection, environment variables for sensitive data. |
| **Push Notifications** | APNs for iOS |
| **Spotify Integration** | OAuth 2.0 flow for user authentication, real-time track search, and top tracks retrieval. |
 | **CI/CD** | GitHub Actions for automated deployment to Azure App Service. |

---

## 📱 Demo

### Authentication & Onboarding
<p align="center">
  <img src="screenshots/spotify_continue.jpg" width="250" alt="Spotify Continue" style="margin-right: 150px;">
  <img src="screenshots/accept_scope.jpg" width="239" alt="Spotify Accept Scope">
</p>


### Core User Flow

<p align="center">
  <img src="screenshots/feed-locked-theme.jpg" width="270" alt="Feed Locked" />
  <img src="screenshots/search-track.jpg" width="270" alt="Song Search" />
  <img src="screenshots/confirm-post.jpg" width="270" alt="Confirm Post" />
</p>

1. **Feed locked** – the feed is locked until you share today’s track
2. **Search a track** – search Spotify’s library and select a song to share.
3. **Confirm post** – optionally add a note, then post 

<p align="center">
  <img src="screenshots/feed.jpg" width="350" alt="Feed unlocked" /><br/>
</p>

<p align="center">
  <b>Feed</b> – Once you post, the feed unlocks to show friends' daily tracks.</p>


<p align="center">
  <img src="screenshots/comments-view.jpg" width="320" alt="Comments" /><br/>
</p>


<p align="center">
  <b>Social interactions</b> – You can like, comment and reply to your friends.</p>

<p align="center">
  <img src="screenshots/post-reminder.jpg" width="280" height="290" alt="Push Notification" />
  <img src="screenshots/soical-notifications2.jpg" width="280" height="290" alt="Comment Notification" /><br/>
</p>

<p align="center">
  <b>Notifications</b> – Push notifications for daily reminders (if you didn't post yet) and social interactions.</p>

<!-- <table align="center">
  <tr>
    <td align="center">
      <img src="screenshots/post-reminder.jpg" width="260" alt="Push Notification" /><br/>
  <sub><b>Daily reminder</b> – if you haven’t posted yet, you’ll get a push notification to share your track.</sub>
</p>
    </td>
    <td align="center">
         <img src="screenshots/soical-notifications2.jpg" width="260" alt="Comment Notification" /><br/>
  <sub><b>Social notifications</b> – get notified when friends like or comment on your posts.</sub>
    </td>
  </tr>
</table> -->

### Profile Page
<p align="center">
  <img src="screenshots/profile-grid-view.jpg" width="270" alt="Profile Grid View" />
  <img src="screenshots/list-view.jpg" width="270" alt="Profile List View" />
  <img src="screenshots/top-tracks.jpg" width="270" alt="Top Tracks" />
</p>


1. **Profile overview** – Shows your daily song history in a grid by default.  
   Next to your profile picture you can see your **streak** (number of consecutive days posted).  
   Underneath is the **Top Tracks This Month** carousel.

2. **Song history views** – Tap the **Grid / List** toggle above *Song History* to switch between a visual grid and a compact list of your posts.

3. **Top tracks picker** – Choose up to **10 of your most listened tracks on Spotify this month** to feature at the top of your profile.


<p align="center">
  <img src="screenshots/post-options.jpg" width="270" alt="Post Options" />
  <img src="screenshots/view-theme.jpg" width="270" alt="View Theme" /><br/>
</p>

<p align="center">
  <b>Post options</b> – You can hide a post from your profile or tap to see its theme.
</p>

<p align="center">
  <img src="screenshots/edit-profile.jpg" width="350" alt="Edit Profile" /><br/>
</p>

<p align="center">
  <b>Edit Profile</b> – Change profile picture, username, light/dark mode or delete account.
</p>


### Admin Features
<p align="center">
    <img src="screenshots/admin-create-theme.jpg" width="250" alt="Admin Create Theme" style="margin-right: 150px;">
    <img src="screenshots/admin-schedule-theme.jpg" width="247" alt="Admin Schedule Theme">
</p>


## Try the App
The app is currently available in **TestFlight**. If you'd like to try it out, please send me an email at other.robertg@gmail.com and I'll reach back.