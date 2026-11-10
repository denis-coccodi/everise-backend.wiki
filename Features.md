
# Features

How each feature works inside the backend. Each has a [frontend twin](https://everise.dev/docs/frontend/features/) for how it works in the browser, and the [site guide](https://everise.dev/guide/) explains it to players.

| Feature | Module | Source of data | Who can use it |
|---|---|---|---|
| [Posts, comments and media](Posts-comments-and-media) | `src/articles`, `src/media`, `src/files` | Everise database, R2, GIPHY | Everyone reads; members write |
| [Discord, Weekly and Hunts](Discord-Weekly-and-Hunts) | `src/discord`, `src/relays` | Discord webhook, widget and followed channels | Everyone reads the tabs; members share |
| [Party Finder](Party-Finder) | `src/party-finder`, `src/party-finder-shares` | xivpf.com | Everyone browses; members share |
| [Market History](Market-History) | `src/market` | Universalis, XIVAPI | Members |
| [Events and Venues](Events-and-Venues) | `src/events`, `src/venues` | Partake, FFXIV Venues | Everyone browses; members share |
| [The Waking Sands](The-Waking-Sands) | `src/waking-sands` | Workers AI | Members |
| [Notifications and live updates](Notifications-and-live-updates) | `src/notifications`, `src/live` | Site activity | Members; everyone connected |
| [Duty Roulette and game data](Duty-Roulette-and-game-data) | `src/duties`, `src/roulette-posts` | XIVAPI | Everyone |
| [Fight planner](Fight-planner) | `src/planner` | FFLogs v2 API | Members; guests limited (`planner` flag) |
| [Admin](Admin) | `src/admin` | `ADMIN_EMAILS` | Admins |
