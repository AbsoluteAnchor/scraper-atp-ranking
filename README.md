[Scraper Atp Ranking](https://apify.com/martin0925/scraper-atp-ranking?fpr=data)

# ATP Rankings Scraper 🎾

This actor scrapes ATP tennis rankings from the official ATP website, allowing you to parse both singles and doubles rankings with flexibility on the number of players you want to scrape. You can customize the actor's behavior by providing input parameters for the desired number of players and the ranking type (singles or doubles).

## Features 🔓

- Scrape ATP rankings for **singles** or **doubles** players.
- Dynamically adjust the number of players to scrape (you can set a custom number of players).
- Parse various details including rank, player name, nationality, age, points, points change, and more.

## Input Parameters 🖱️

This actor accepts the following input parameters:

- **`number`** (optional, default: `100`): The number of players you want to scrape. For example, set `number = 200` to scrape the top 200 players.
- **`url`** (optional, default: `'https://www.atptour.com/en/rankings/singles'`): The URL to scrape rankings from. The URL can be for singles or doubles rankings. If you want to scrape doubles rankings, use `'https://www.atptour.com/en/rankings/doubles'`.

## Example Input JSON:

```
{
	"url": "https://www.atptour.com/en/rankings/doubles",
  	"number": 200
}
```

This example will scrape doubles rankings for the top 200 players.

## Output

The scraper will return the following details for each player:

- **rank**: Player's rank (integer).
- **rankUpChange**: Rank change (integer).
- **name**: Player's name (string).
- **nationality**: Player's nationality (string).
- **age**: Player's age (integer).
- **points**: Player's total points (integer).
- **pointsChange**: Change in points (integer).
- **tournamentPlayed**: Number of tournaments played (integer).
- **pointsDropping**: Points dropping from rankings (integer).
- **pointsNext**: Points the player will earn next (integer).

## Example Output:

```
[
    {
        "rank": 1,
        "rankUpChange": 0,
        "name": "Jannik Sinner",
        "nationality": "ita",
        "age": 23,
        "points": 10880,
        "pointsChange": 500,
        "tournamentPlayed": 16,
        "pointsDropping": 0,
        "pointsNext": 0
    },
    ...
]
```

## Dependencies

- **Apify SDK**: For orchestrating the actor and managing input/output.
- **Crawlee**: A modern scraping library that integrates with Puppeteer for headless browser crawling.