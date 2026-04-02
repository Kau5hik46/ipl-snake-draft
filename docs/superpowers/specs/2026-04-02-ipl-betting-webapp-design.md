# IPL Betting Webapp — Design Spec

## Overview

A mobile-first PWA where two players (Kaushik and Sonaal) bet against each other on IPL matches. Each player picks 4 batsmen and 2 bowlers per match via a snake draft. Scores are fetched from CricBuzz, differences calculated, and a running ledger tracks who owes whom.

## Players

- Hardcoded two players: **Kaushik** and **Sonaal**
- PIN-based authentication, no email/OAuth
- No matchmaking — fixed pair for the season

## Rules

### Betting Mechanics
- Each side picks **4 batsmen** and **2 bowlers** per match
- **Run multiplier:** Net difference in batsmen runs scored x 10 Rs
- **Wicket multiplier:** Net difference in bowler wickets taken x 100 Rs
- Only raw runs and raw wickets count — no strike rate, economy, or bonus

### Draft Rules
- **Snake draft for batsmen (8 picks):** Starter picks 1st, 3rd, 5th, 7th; Other picks 2nd, 4th, 6th, 8th
- **Bowler draft (4 picks):** Opposite player starts — Other picks 1st, 3rd; Starter picks 2nd, 4th
- Starting player alternates each match
- 1-minute timer per turn during live draft

### Pick Types
- **By name:** "Virat Kohli" — explicit, takes precedence in conflicts
- **By relative position:** Stored as `TEAM:position` (e.g., `SRH:3`, `MI:opener`) — resolved once batting order is known
- Name picks always take precedence over relative picks in conflicts
- Conflict resolution: if a relative pick resolves to an already-taken player, cascade to the next player in batting order for that team. If no eligible player remains, the pick is void (scores 0).

### Pre-Draft
- Players can save a ranked list of preferred picks before the draft window opens
- During live draft, if a player times out, their next pre-draft pick auto-submits
- If a pre-draft player is already taken, substitute with the next ranked player from the pre-draft list
- Empty slots with no pre-draft fallback: assign the highest-available player by batting/bowling order from the match's playing XI

### Timing
- Picks must happen between toss and match start
- Both players click "Start Draft" to begin the live draft window
- If only one player clicks ready, draft auto-starts 5 minutes before the scheduled match start time (e.g., 7:25 PM for a 7:30 PM match, 3:25 PM for a 3:30 PM match)
- Failure to complete picks: 100 Rs fine

### Season Rules
- Bets settled in cash at end of season (or earlier by mutual agreement)
- No dropping mid-season — 5000 Rs fine + outstanding amounts

## Architecture

### Stack
- **Frontend:** React + TypeScript + Tailwind CSS (PWA, mobile-first)
- **Backend:** Node.js (Express or Fastify) + PostgreSQL
- **Real-time:** WebSocket for live draft only
- **Deployment:** Vercel (frontend) + Render (backend + PostgreSQL)

### Approach
- REST API for all standard operations (auth, matches, ledger, scores)
- WebSocket connection activated only during the live draft window for real-time turn-by-turn picks
- Ledger updates on pull-to-refresh (no real-time push)

## Data Model

### Players
| Column | Type | Notes |
|--------|------|-------|
| id | UUID | PK |
| name | VARCHAR | Kaushik / Sonaal |
| pin_hash | VARCHAR | Hashed PIN |
| created_at | TIMESTAMP | |

### Seasons
| Column | Type | Notes |
|--------|------|-------|
| id | UUID | PK |
| name | VARCHAR | e.g. "IPL 2026" |
| tournament_type | VARCHAR | IPL, etc. |
| is_active | BOOLEAN | |

### Matches
| Column | Type | Notes |
|--------|------|-------|
| id | UUID | PK |
| season_id | UUID | FK → Seasons |
| team_home | VARCHAR | |
| team_away | VARCHAR | |
| match_date | DATE | |
| start_time | TIMESTAMP | |
| toss_time | TIMESTAMP | Nullable, filled when detected |
| status | ENUM | upcoming / drafting / live / completed |
| playing_xi_home | JSONB | Array of player objects |
| playing_xi_away | JSONB | Array of player objects |
| first_pick_player_id | UUID | FK → Players, alternates each match |

### Drafts
| Column | Type | Notes |
|--------|------|-------|
| id | UUID | PK |
| match_id | UUID | FK → Matches |
| player_id | UUID | FK → Players |
| pre_draft | JSONB | Ranked list of preferred picks |
| draft_started_at | TIMESTAMP | Nullable |
| is_ready | BOOLEAN | Clicked "Start Draft" |

### Picks
| Column | Type | Notes |
|--------|------|-------|
| id | UUID | PK |
| match_id | UUID | FK → Matches |
| player_id | UUID | FK → Players |
| pick_type | ENUM | batsman / bowler |
| pick_order | INT | 1-8 for batsmen, 1-4 for bowlers |
| pick_value | VARCHAR | Player name or relative position (e.g. `CSK:opener`) |
| pick_mode | ENUM | name / relative |
| resolved_player_name | VARCHAR | Filled once resolved |
| runs_scored | INT | Nullable, filled post-match |
| wickets_taken | INT | Nullable, filled post-match |

### Ledger
| Column | Type | Notes |
|--------|------|-------|
| id | UUID | PK |
| match_id | UUID | FK → Matches |
| run_difference | INT | Absolute difference in runs |
| run_amount | INT | run_difference x 10 |
| wicket_difference | INT | Absolute difference in wickets |
| wicket_amount | INT | wicket_difference x 100 |
| net_amount | INT | run_amount + wicket_amount |
| owes_player_id | UUID | FK → Players (who owes) |
| owed_player_id | UUID | FK → Players (who is owed) |
| settled | BOOLEAN | Default false |

### Fines
| Column | Type | Notes |
|--------|------|-------|
| id | UUID | PK |
| match_id | UUID | FK → Matches (nullable for season-level fines) |
| player_id | UUID | FK → Players |
| fine_type | ENUM | missed_draft / mid_season_drop |
| amount | INT | 100 or 5000 |
| settled | BOOLEAN | Default false |

## API Design

### REST Endpoints

**Auth**
- `POST /auth/login` — PIN login, returns JWT

**Matches**
- `GET /matches` — list matches for active season (filterable by status)
- `GET /matches/:id` — match detail with playing XI, picks, scores

**Draft**
- `GET /matches/:id/draft` — current draft state (picks so far, whose turn, timer)
- `PUT /matches/:id/pre-draft` — save/update pre-draft ranked picks
- `POST /matches/:id/draft/ready` — signal "Start Draft"
- `POST /matches/:id/draft/pick` — make a pick during live draft

**Ledger**
- `GET /ledger` — season running total + per-match breakdown
- `GET /ledger/:matchId` — single match breakdown

**Admin**
- `PUT /admin/matches/:id/scorecard` — manual score correction

### WebSocket Events (Draft only)
- `draft:started` — both ready or 7:25 PM reached
- `draft:turn` — whose turn + timer start
- `draft:pick` — opponent made a pick
- `draft:timeout` — auto-submitted from pre-draft
- `draft:complete` — all picks locked

## CricBuzz Data Scraping

### Cron Jobs
| Job | Schedule | Purpose |
|-----|----------|---------|
| Schedule sync | Daily | Fetch upcoming IPL matches |
| Playing XI sync | Every 5 min, match day, starting 1hr before | Populate team sheets |
| Toss detection | Every 2 min around match time | Flip status to DRAFTING |
| Scorecard sync | During match + post-match | Fetch batting/bowling figures |
| Result processing | After scorecard finalized | Resolve picks, calculate ledger |

### Data Required Per Match
- Teams, date, start time
- Playing XI (11 per side)
- Batting scorecard (player name, runs scored)
- Bowling scorecard (player name, wickets taken)

### Resilience
- Scraper failure keeps match in current state — no silent data loss
- Manual override via admin endpoint for score corrections

## Frontend Screens

### 1. Login
- PIN entry for Kaushik or Sonaal

### 2. Dashboard (Home)
- Today's match card with current status
- Running season ledger summary
- Pull-to-refresh

### 3. Pre-Draft
- Accessible before draft window
- Ranked list of batsmen and bowler picks (drag to reorder)
- Supports both name and relative position picks
- Saved to server as draft fallback

### 4. Live Draft
- Real-time snake draft view via WebSocket
- Shows: whose turn, 1-min countdown, picks made (both sides)
- Pick by tapping player or typing relative position
- "Start Draft" button with ready status for both players
- Auto-starts 5 min before scheduled match start if opponent hasn't readied up

### 5. Match View
- Side-by-side picks comparison
- Post-match: runs/wickets per pick, calculation breakdown
- Run diff x 10 + wicket diff x 100 = net amount

### 6. Ledger
- Season match-by-match breakdown
- Running total
- Fines listed separately
- Pull-to-refresh

## Deployment

- **Frontend:** Vercel (automatic deploys from main branch)
- **Backend:** Render (Node.js web service + PostgreSQL)
- **Cost:** Free tier for both

## Future Extensions
- Support for other T20 leagues beyond IPL
- Splitwise integration for auto-settlement
- Push notifications
