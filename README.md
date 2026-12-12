# AoE4 Draft Arena

## Local (no install)
Open `index.html` in your browser. Choose names, format and first picker, then pass the screen back and forth. Current state is saved in browser local storage when supported.

## Online (two browsers)
Requires Node.js 20+. No dependencies or database.

```sh
npm start
```
Open http://localhost:3000. For remote play, deploy the folder to a Node hosting service (e.g. Render web service: build command `npm install`, start command `npm start`) or otherwise make the server reachable by both players. Create an online room and copy the guest invite link. The host and guest can only make choices on their own turn; the host records results. Do not share the invite beyond the intended guest. Room state is kept in server memory and will be lost if the process restarts; inactive rooms expire after 24 hours. A free host may restart or sleep. No account system or public room directory.

## Draft rules
- 2 map bans per player; alternating turns. 1 map pick each for BO3 or 2 each for BO5; pick order determines game order. Random remaining map is the decider.
- 3 global civilization bans per player, then 3 exclusive civilization picks each.
- Assign civilizations to every game, alternating the first chooser by game. All three drafted civilizations must be used in the first three games; games 4–5 start a fresh no-repeat cycle.
- First to 2 (BO3) or 3 (BO5). Results can be corrected using Undo last result. Unneeded games are marked unplayed.
- December 2026 Season 15 roster and map pool are bundled as a static snapshot. Update arrays in both `core.js` and the inline core in `index.html` when the ranked rotation changes. Source: https://aoe4analyzer.app/ and https://aoe4analyzer.app/civilization-stats/matchups

## Test
`npm test`