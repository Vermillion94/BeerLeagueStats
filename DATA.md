# The data

Everything wizards work with comes from one SQLite file: the league website's
**public export**, downloaded nightly into `data/beerleague_backup_<date>.db`
by the Sync Database workflow. It holds only public data: match results and
stats, picks and bans, rosters, Riot IDs and published ratings. Emails, notes,
rating requests and anything else private are not in it; the website builds it
from an allowlist, so a column that isn't listed here doesn't exist in the file.

Open it with anything that reads SQLite: Python's `sqlite3` or pandas
(`pd.read_sql`), DB Browser for SQLite, DuckDB, R's `RSQLite`.

```python
import sqlite3, glob, pandas as pd
db = sorted(glob.glob("data/*.db"))[-1]          # newest snapshot
con = sqlite3.connect(db)
games = pd.read_sql("SELECT * FROM match WHERE status = 'COMPLETED'", con)
```

`app/data_loader.py` and `app/league.py` already load all of this into tidy
DataFrames; reuse them before writing your own joins.

## How the tables connect

- `season` → `series` (seasonId) → `match` (seriesId, gameNumber) → `player_stats` / `team_stats` (matchId)
- `player_stats.summonerId` → `summoner.id` → `summoner.userId` → `user.id`
- `match.team1Id` / `team2Id` / `winnerId` → `team.id`; `season_team` ties a team to a season
- `draft_session.matchId` → `match.id`; `draft_action.sessionId` → `draft_session.id`
- Ids are stored as text in some tables and numbers in others; compare them as strings.

## Gotchas

- **Standings use regular-season series only.** Skip `series.isOog = 1` (exhibitions), playoff series, and dropped teams (`season_team.dropped`). `app/league.py` implements the website's exact rules.
- **KDA is (kills + assists) / deaths on totals**, never an average of per-game KDAs.
- **A player's team in a game** comes from the game itself (`player_stats.win` against `match.winnerId`), not from `team_member`, which is today's roster.
- **Bans:** since December 2026 lobbies are blind pick, so picks and bans come from the site draft (`draft_action`). `match.team1Ban*` holds the site draft's bans.

## Tables and columns

### `match`

One game. `team1Id`/`team2Id`/`winnerId` are team ids; bans are champion ids (`team1Ban1`–`team1Ban5` belong to team1). `week` is NULL for pre-season games; `group` is the season group.

`id`, `seasonId`, `team1Id`, `team2Id`, `winnerId`, `callbackGameId`, `gameNumber`, `status`, `createdAt`, `updatedAt`, `seriesId`, `team1Ban1`, `team1Ban2`, `team1Ban3`, `team1Ban4`, `team1Ban5`, `team2Ban1`, `team2Ban2`, `team2Ban3`, `team2Ban4`, `team2Ban5`, `week`, `group`

### `player_stats`

One player in one game: Riot match-v5 stats. `summonerId` → `summoner.id`; `teamId` is the side (100 blue, 200 red); `position` is the lane; `roleBoundItem` is the role-quest item; `gold15`/`cs15`/`xp15` are values at 15:00.

`id`, `matchId`, `summonerId`, `kills`, `deaths`, `assists`, `cs`, `goldEarned`, `goldSpent`, `visionScore`, `createdAt`, `updatedAt`, `doubleKills`, `tripleKills`, `quadraKills`, `pentaKills`, `totalDamageDealt`, `totalDamageTaken`, `damageDealtToBuildings`, `damageDealtToObjectives`, `damageDealtToTurrets`, `damageSelfMitigated`, `magicDamageDealtToChampions`, `physicalDamageDealtToChampions`, `trueDamageDealtToChampions`, `totalDamageDealtToChampions`, `totalHeal`, `totalHealsOnTeammates`, `totalDamageShieldedOnTeammates`, `totalTimeCCDealt`, `totalPings`, `enemyMissingPings`, `enemyVisionPings`, `getBackPings`, `holdPings`, `wardsKilled`, `visionWardsBoughtInGame`, `wardsPlaced`, `spell1Casts`, `spell2Casts`, `spell3Casts`, `spell4Casts`, `championName`, `item0`, `item1`, `item2`, `item3`, `item4`, `item5`, `item6`, `summoner1Id`, `summoner2Id`, `roleBoundItem`, `teamId`, `win`, `gameDuration`, `position`, `gold15`, `cs15`, `xp15`, `lanePosition`, `abilityUses`, `buffsStolen`, `killParticipation`, `killsNearEnemyTurret`, `fistBumpParticipation`, `outnumberedKills`, `quickCleanse`, `saveAllyFromDeath`, `skillshotsDodged`, `skillshotsHit`, `soloKills`, `survivedSingleDigitHpCount`, `takedownsInAlcove`, `teamDamagePercentage`, `epicMonsterSteals`, `firstBloodKill`, `firstTowerKill`, `objectivesStolen`, `turretPlatesTaken`, `turretTakedowns`, `dragonKills`

### `team_stats`

One team in one game: kills, gold, objectives. `teamId` is the league team id.

`id`, `matchId`, `teamId`, `kills`, `deaths`, `assists`, `gold`, `damageDealt`, `damageTaken`, `turrets`, `dragons`, `barons`, `inhibitors`, `heralds`, `createdAt`, `updatedAt`

### `series`

A Bo1/Bo3/Bo5 between two teams. `seriesType` (regular season / playoffs), `isOog` = out-of-group exhibition (never counts in standings), `status`, `winnerId`.

`id`, `seasonId`, `team1Id`, `team2Id`, `winnerId`, `createdAt`, `updatedAt`, `week`, `scheduledAt`, `subPenaltyChoice`, `status`, `seriesType`, `format`, `playoffRound`, `vodUrl`, `resultReason`, `label`, `isOog`, `seedSlot1`, `seedSlot2`, `feed1`, `feed2`, `bracketSide`

### `season`

A season: format, groups, salary cap, schedule settings. `band` is the league (Stout, Lite, …).

`id`, `name`, `band`, `cycleKey`, `logo`, `startDate`, `endDate`, `status`, `createdAt`, `updatedAt`, `maxTeams`, `minTeams`, `registrationDeadline`, `registrationOpen`, `tournamentConfig`, `grouped`, `groups_count`, `rr_type`, `format_type`, `swiss_rounds`, `series_format`, `playoff_teams`, `playoff_format`, `bye_weeks`, `playoff_round_weeks`, `gameDayOfWeek`, `gameTimeLocal`, `gameSlotLabel`, `tiebreakerRules`, `oog_config`, `maxRosterSize`, `salaryCap`, `individualCap`, `bannedRankTier`, `minAccountLevel`, `minAccountLevelEnforced`, `draftMode`, `description`, `bracketImage`, `currentWeekOverride`, `featuredSeriesId`, `tradeDeadlineWeek`, `castQuota`, `championTeamId`

### `season_team`

A team's entry in a season: `seed`, `groupName`, `salaryTotal`, `playerSalaries` (JSON: each player's rating that season), `startingLineup`, `dropped`/`dropMode`.

`id`, `seasonId`, `teamId`, `approved`, `startingLineup`, `salaryTotal`, `seed`, `groupName`, `teamName`, `teamTag`, `teamLogo`, `playerSalaries`, `appliedAt`, `createdAt`, `updatedAt`, `dropped`, `dropMode`

### `team`

A team (teams persist across seasons; `formerNames` lists old names).

`id`, `name`, `tag`, `createdAt`, `updatedAt`, `logo`, `color`, `formerNames`

### `team_member`

Who is on which team now, with `role` (captain/player) and `lolRole` (lane).

`id`, `userId`, `teamId`, `role`, `lolRole`, `createdAt`, `updatedAt`

### `user`

A player: `username`, current published rating (`salary`), `rank`, `preferredRoles`. Nothing personal.

`id`, `username`, `image`, `rank`, `salary`, `salaryUpdatedAt`, `preferredRoles`, `lookingForTeam`, `willingToSub`, `createdAt`

### `summoner`

A Riot account linked to a player (`userId`): Riot ID (`riotIdGameName#riotIdTagline`), `puuid`, `isPrimary`.

`id`, `userId`, `riotIdGameName`, `riotIdTagline`, `createdAt`, `updatedAt`, `isPrimary`, `puuid`, `summonerLevel`

### `draft_session`

A site draft for one game (`matchId`): sides (`blueTeamId`/`redTeamId`), fearless mode, penalty bans, `phase` (COMPLETE = finished).

`id`, `matchId`, `seriesId`, `phase`, `timerDuration`, `fearlessMode`, `disabledChampionIds`, `extraBanIds`, `blueTeamId`, `redTeamId`, `blueTeamName`, `redTeamName`, `exhibitionChainId`, `createdAt`, `completedAt`, `penaltyBans`, `blueDrafterId`, `redDrafterId`, `voidedAt`, `replacedByDraftId`, `flipCallerTeamId`, `flipCall`, `flipResult`

### `draft_action`

One pick or ban in a site draft, in order (`actionIndex`), by side (`team` = blue/red), with `championId`/`championName`.

`id`, `sessionId`, `actionIndex`, `actionType`, `team`, `championId`, `championName`, `createdAt`

### `series_sub`

Subs recorded on the series page: who subbed for which team, in which role, and the kind of sub.

`id`, `seriesId`, `teamId`, `userId`, `role`, `kind`, `replacesId`, `fromGame`, `untilGame`, `declaredAt`, `withdrawnAt`, `waivedAt`

### `series_prediction`

Crystal Ball picks: a player's predicted winner/score for a series.

`id`, `seriesId`, `userId`, `predictedWinnerId`, `predictedScore`, `createdAt`, `updatedAt`

### `historical_rank`

Past ranked-season ranks per Riot account (`summonerId`).

`id`, `summonerId`, `season`, `queueType`, `tier`, `division`, `leaguePoints`, `rankPoints`, `weightedPoints`, `endTier`, `endDivision`, `endRankPoints`, `endWeightedPoints`, `createdAt`

### `rank_snapshot`

Point-in-time ranked snapshots per player.

`id`, `userId`, `puuid`, `queue`, `tier`, `division`, `leaguePoints`, `points`, `wins`, `losses`, `summonerLevel`, `takenAt`

### `playoff_config`

A season's bracket format and round formats.

`seasonId`, `bracketType`, `teamsCount`, `roundFormats`, `manualSeeding`, `createdAt`, `updatedAt`

### `disabled_champion`

Champions disabled for a whole season.

`id`, `seasonId`, `championId`, `championName`, `reason`, `createdAt`

### `season_badge`

Badges awarded to players for a season.

`id`, `seasonId`, `userId`, `badgeKey`, `displayName`, `color`, `description`, `awardedAt`

### `profile_award`

Awards shown on player profiles.

`id`, `userId`, `title`, `eventLabel`, `description`, `color`, `awardedAt`

### `archive_appearance`

Imported history from seasons before the site.

`id`, `seasonNumber`, `league`, `playerKey`, `displayName`, `role`, `teamTag`, `isChampion`, `userId`

### `org`

Orgs: groups of teams from different leagues.

`id`, `name`, `tag`, `blurb`, `badge`, `status`, `createdAt`

### `org_team`

Which teams belong to which org, and when.

`id`, `orgId`, `teamId`, `status`, `joinedAt`, `leftAt`

