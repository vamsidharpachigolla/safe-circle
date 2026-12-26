# SafeCircle: social + safety prototype

**Status: development MVP, not an emergency dispatch system or production-secure messenger.** Responsive web UI works in modern desktop and mobile browsers. It is not a native Android or iOS app.

## Setup
Requires Node.js 20+ and a C++ build environment for better-sqlite3.

```bash
npm install
cp .env.example .env
# Edit .env: set JWT_SECRET to a long random secret
npm run dev
```

Open http://localhost:3000. For geolocation on another device, serve over HTTPS. Create two accounts in separate browser sessions, find each other by username, add as friends, and exchange messages.

## Features in this prototype
- Email/password registration and login with bcrypt and JWT
- Username search, reciprocal friend connection (simplified, no approval)
- Real-time text chat via Socket.IO; one-time-read text message endpoint
- Text statuses hidden after 24 hours
- Opt-in 15-minute location sharing to friends; Google Maps external links
- Confirmed SOS with GPS and alert to online friends; server records alert
- SQLite schema automatically initialized

## API
Authenticated endpoints use `Authorization: Bearer <token>` and JSON.

| Method | Path | Purpose |
|---|---|---|
| POST | /api/register | name, username, email, password |
| POST | /api/login | email, password |
| GET | /api/me | Current user |
| GET | /api/users?q= | Search usernames |
| POST | /api/friends/:id | Connect users (prototype) |
| GET | /api/friends | Friend list |
| GET | /api/messages/:other | Conversation |
| POST | /api/messages | recipient, body, viewOnce |
| POST | /api/messages/:id/open | Read one-time message |
| POST | /api/status | body, visibility |
| GET | /api/status | Active visible statuses |
| POST | /api/status/:id/view | Record a view |
| POST | /api/location | lat, lng, minutes |
| DELETE | /api/location | Stop sharing |
| GET | /api/locations | Shared locations |
| POST | /api/sos | confirmed, type, description, lat, lng |
| GET | /api/health | Health check |

## Missing before production
Phone OTP, Google/Apple sign-in, biometrics, contact sync, QR, media storage, true end-to-end encryption, private-key management, ad deduplication, full status viewers, notifications, weather, embedded Google Maps, nearby responders, responder agreements/verified delivery, offline SOS, accident detection, admin dashboard, native mobile packaging, rate limiting, CSRF/XSS review, consent workflow, retention controls, abuse reporting, tests, monitoring and deployment.

**Privacy caveat:** The prototype server can read message bodies and location coordinates. One-time messages are not guaranteed to disappear from logs, backups or screenshots. Never use this build for real emergency response. Only verified responder integrations should be labeled as delivered.

## Demo walkthrough
1. Register two test accounts in different browsers.
2. Search a username and add as friend.
3. Send normal and one-time text messages.
4. Post a friends-only status and refresh the other browser.
5. Grant geolocation and share location for 15 minutes.
6. Test SOS with consent; see the other account's online notification. **No emergency services are contacted.**

Screenshots and a recorded demonstration video are not included. GitHub publishing requires a connected authenticated GitHub account.
