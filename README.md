# K-pop Comeback Strategy: Does Song Mood Matter?

**Business question:** A mid-tier K-pop agency is planning its next comeback. Which song traits go with stronger Spotify popularity once an artist's existing fame is accounted for, and which only look important because of who released the song?

**Answer:** Don't choose a comeback song just because it's happier, more energetic or more danceable. Among mid-tier acts, those traits were linked to a difference of less than 1.5 points out of 100 in Spotify popularity.

**[View the interactive dashboard](https://public.tableau.com/views/K-popComebackStrategyDoesSongMoodMatter/Dashboard1)**

![Dashboard](dashboard.png)

## Key findings

I compared each song with its own artist's average. The table shows how much better (or worse) songs did when they had more of a trait than that artist's usual.

| Trait | Lower tier | **Mid tier** | Top tier |
|---|---|---|---|
| Danceability | +0.9 | **+1.3** | +1.3 |
| Energy | +1.9 | **-0.9** | +1.9 |
| Happiness (valence) | +1.3 | **+0.3** | +0.3 |

No gap reaches 2 points in any tier. For scale, a typical mid-tier song lands about 11 points from its artist's average.

## Why compare artists with themselves?

A BTS song has a huge advantage before anyone hears it. Comparing songs across artists mixes up the effect of the song with the effect of the artist's fanbase. Measuring each song against its own artist's average removes most of that difference.

## Cleaning the data

| Step | Songs left |
|---|---|
| Original data, 111 acts | 8,528 |
| Removed live and concert albums | 6,916 |
| Kept the most popular copy of repeated songs | 6,020 |
| Dropped acts with fewer than 10 songs | 5,952 |
| Removed remixes and instrumentals | 5,710 |

- **Live albums were distorting the results.** iKON ranked surprisingly low, so I looked at their tracks: 192 of 365 were live recordings. Removing them raised their average popularity from 16.9 to 23.7.
- **I checked the live album rule by eye.** Searching for "live" also caught studio releases such as BIGBANG's *ALIVE* and Stray Kids' *GO LIVE*, so I put those back.
- **I kept Japanese versions** as separate releases. One could argue they are versions of the same song.
- **I changed datasets early on.** The "k-pop" label in my first dataset included artists such as Jack Harlow.

## Streaming tiers

Tiers use each act's average Spotify popularity: lower (under 25), mid (25-45) and top (45+). They describe streaming strength around 2022, not an act's influence or legacy. I set the tiers before removing remixes and instrumentals, so a few acts sit just past a cutoff.

## Limitations

- These results show association, not cause.
- Spotify popularity is not chart rank, and it favors recent plays.
- The data is a snapshot from around 2022 and has no release dates, so I couldn't account for a song's age, its season or an artist's growth over time.
- It doesn't record promotion, or whether a song was a title track or a B-side.

## Next steps

Since song mood explained so little, I'd look for what does matter:

- Title tracks compared with B-sides
- Length and size of the promotion period
- Release timing, including season and competing comebacks
- Language of the release

## Tools

Python (pandas), Tableau Public, Git

## Run it yourself

Open `kpop_agency_analysis.ipynb` in Google Colab and choose **Runtime > Run all**. The data loads from its original source.

## Data

[UCLA Data Science Union](https://github.com/the-data-science-union/DSU-S2022-BTS), built from Eric Wan's [Kpop Artists and Full Spotify Discography](https://www.kaggle.com/datasets/ericwan1/kpop-artists-and-full-spotify-discography) on Kaggle.
