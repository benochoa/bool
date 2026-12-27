# bool

A social matchmaking app for **groups**, not individuals. Your group browses other groups in its city, and when both sides are interested, the two groups get a shared chat.

Built with Expo SDK 54, expo-router 6, React Native 0.81, React 19 and TypeScript, on a Supabase backend.

## How matching works

1. **For You:** any member taps ✓ on another group, which suggests it to their own group.
2. **Pending:** the group leader reviews the suggestion and either sends or removes it.
3. **Sent:** the request waits on the other group.
4. **Received:** the other group sees the request, and its leader approves or declines it.
5. **Chats:** once approved, it's a match, and both groups share a chat.

Someone can belong to several groups. The app always acts as one of them at a time, chosen with the group switcher.

## Features

- **Profiles and groups:** photos, Q&A cards that can be reordered, and age, gender, city and college. Groups are joined by invite code, and the leader can remove members, hand over leadership or dissolve the group.
- **Chats:** photos, videos, voice messages with waveforms, replies and reactions, with live updates.
- **Private group spaces:** every group has its own group chat, plus a separate discussion about each group in Pending, Sent or Received. The other group can't see either.
- **Notifications:** push notifications, in-app banners and unread badges. Tapping a notification opens the relevant screen.
- **Safety:** report and block, private media storage, rate limits, and CAPTCHA-protected phone sign-in.
- **Account:** history of past groups and their matches, bug reports and account deletion.

## Getting started

You need Node.js and npm, plus a phone, Android emulator or iOS simulator.

```bash
npm install
npm start
```

The app connects to the hosted Supabase project configured in [supabaseClient.ts](supabaseClient.ts), so there is no local database to set up. Anything you do in development changes that project's real data.

Remote push notifications don't work in Expo Go on Android; use a [development build](https://docs.expo.dev/develop/development-builds/introduction/) to test them.

| Command | What it does |
| --- | --- |
| `npm start` | Start the Expo dev server |
| `npm run android` / `ios` / `web` | Start it and open that platform |
| `npx expo start --tunnel` | Test on a phone that's on a different network |
| `npx expo start -c` | Start with a cleared cache |
| `npm run lint` | Run ESLint |
| `npx tsc --noEmit` | Check types |

There is no automated test suite, so check changes by running the app.

## Project structure

| Path | Contents |
| --- | --- |
| [app/](app/) | Screens and navigation: login, plus the Explore, Received, Groups, Chats and Profile tabs |
| [components/](components/) | UI, grouped into `chats`, `groups`, `posts`, `profile` and shared `ui` |
| [hooks/](hooks/) | Session, current group, notifications, badges and other shared state |
| [lib/](lib/) | Supabase reads and writes, uploads and small helpers, mostly one per file |
| [constants/](constants/) | Theme, layout and country codes |
| [assets/](assets/) | Images, icons, animations, and the city and college lists |
| [supabase/](supabase/) | Database schema mirror and the push notification function |

## Backend

Supabase provides the Postgres database, phone sign-in, media storage and realtime updates. Row-level security controls who can read and write what.

- **[supabase/schema.sql](supabase/schema.sql) is a mirror of the live database, not a migration.** Editing it changes nothing. Make changes in the Supabase dashboard, then run [supabase/introspect.sql](supabase/introspect.sql) there and update the mirror from its output.
- **Apply database changes before the code that depends on them.** Queries for a column that doesn't exist yet will fail.
- **Storage buckets are private.** Load media through the helpers in [lib/storageAuth.ts](lib/storageAuth.ts); public URLs don't work.
- **Push notifications** are sent by the [notify](supabase/functions/notify/index.ts) edge function, which database triggers call. It needs a `WEBHOOK_SECRET` function secret that matches the one in the database, and is deployed with:

  ```bash
  npx supabase functions deploy notify --no-verify-jwt
  ```

## Contributing

See [AGENTS.md](AGENTS.md) for naming and data-fetching conventions.
