## Overview
The `users` table stores all essential information about players in the pong game platform. It includes authentication data, game statistics, player ranking, and timestamps for record management.

## Schema Definition

| Column | Type | Constraints | Default | Description |
|--------|------|-------------|---------|-------------|
| `id` | INTEGER | PRIMARY KEY, AUTOINCREMENT | - | Unique identifier for each user |
| `username` | TEXT | NOT NULL, UNIQUE | - | User's chosen display name |
| `password` | TEXT | NOT NULL | - | Bcrypt-hashed password for authentication |
| `email` | TEXT | NOT NULL, UNIQUE | - | User's email address for account recovery and notifications |
| `games_played` | INTEGER | - | 0 | Total number of completed games |
| `games_won` | INTEGER | - | 0 | Number of games won by the user |
| `games_lost` | INTEGER | - | 0 | Number of games lost by the user |
| `elo_rank` | INTEGER | - | 1000 | Player's skill rating using the ELO ranking system |
| `created_at` | DATETIME | - | CURRENT_TIMESTAMP | When the user account was created |
| `updated_at` | DATETIME | - | CURRENT_TIMESTAMP | When the user record was last modified |
| `deleted_at` | DATETIME | - | NULL | Timestamp for soft deletion (NULL if active) |

## Field Details

### Authentication Fields
- `username`: Used for login and display purposes throughout the application
- `password`: Always stored as a secure hash, never in plain text
- `email`: Used for account recovery and optional communications

### Game Statistics
- `games_played`: Incremented after each completed match
- `games_won`: Incremented after each victory
- `games_lost`: Incremented after each defeat
- Win ratio can be calculated as `games_won / games_played`

### Ranking System
- `elo_rank`: Standard chess-based rating system where:
  - New players start at 1000
  - Higher numbers indicate stronger players
  - Points gained/lost depend on the opponent's rating

### Record Management
- `created_at`: Automatically set when record is created
- `updated_at`: Should be updated whenever the record is modified
- `deleted_at`: Used for GDPR-compliant soft deletion

## Usage Notes

1. Always use parameterized queries when accessing this table to prevent SQL injection
2. Never select the `password` field unless performing authentication
3. For user listings, filter where `deleted_at IS NULL` to show only active users
4. Update `updated_at` to CURRENT_TIMESTAMP when modifying records