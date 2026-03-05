# CLAUDE.md — BotCamp

## Project Overview

BotCamp is a Twitter bot detection and campaign analysis system. It collects tweets via the Twitter Streaming API, identifies bots through temporal behavior analysis (MinHash with equi-probable binning), and detects coordinated campaigns by clustering bots across multiple dimensions (hashtags, mentions, media, retweets, temporal patterns).

## Repository Structure

```
BotCamp/
├── code/                        # Real-time data collection & bot detection
│   ├── collector.py             # Twitter Streaming API listener (filters by keywords)
│   ├── hash.py                  # Real-time bot detection via MinHash
│   ├── hash_with_eqi_prob.py    # Equi-probable binning hash implementation
│   ├── user_listener.py         # Fetches timelines of reported bots
│   └── find_correlation.py      # Computes shifted correlations between user timelines
├── trends/                      # Trending keyword monitoring
│   ├── get_trends.py            # Fetches Twitter trending topics (USA, woeid 23424977)
│   ├── collector.py             # Streams tweets matching trending keywords
│   └── parsing.py               # Analyzes trends, auto-updates trends.txt
├── CampaignDetection/           # Campaign detection & analysis pipeline
│   ├── parse_1.py               # Extracts features from all tweets → features.csv
│   ├── parse_2.py               # Extracts features for detected bots → features_bots.csv
│   ├── parse_step1.py           # Extracts entities from original tweets
│   ├── parse_step2.py           # Extracts entities from bot tweets
│   ├── hashtags_edges.py        # Bot edges by shared hashtags (Jaccard ≥ 0.5)
│   ├── mentions_edges.py        # Bot edges by mutual mentions
│   ├── media_edges.py           # Bot edges by shared media
│   ├── retweets_edges.py        # Bot edges by retweet relationships
│   ├── hashtags.py              # Hashtag graph → community detection (iGraph)
│   ├── mention.py               # Mention graph → community detection
│   ├── media.py                 # Media graph → community detection
│   ├── retweets.py              # Retweet graph → community detection
│   ├── text_dynamics.py         # Text similarity analysis (Jaccard n-grams ≥ 0.50)
│   ├── temporal_clusters.py     # Temporal synchronization clustering
│   ├── Dissimilarity_matrix.py  # Ensemble dissimilarity matrix across 5 dimensions
│   ├── hierarchical_clustering.m # MATLAB hierarchical clustering
│   ├── campaignsFinder.py       # Final campaign extraction → campaigns.csv
│   └── ParsedData/              # Output directory for analysis results
├── Campaign_Detector.sh         # Master orchestration (4-phase pipeline)
├── BotsFinder(Debot).sh         # Runs 3 parallel Debot.sh instances
├── Debot.sh                     # Main data collection loop (100 rounds)
├── keywords_generator.sh        # Dynamic keyword enrichment
├── keywords.txt                 # User-defined search keywords (one per line)
├── trends.txt                   # Auto-updated trending keywords
└── trendwriting.txt             # Synchronization flag (0=ready, 1=writing)
```

Files ending in `~` are editor backup files — do not modify them.

## Data Flow

```
Twitter Streaming API
        ↓
  code/collector.py  →  raw tweet files (1.txt, 2.txt, ...)
        ↓
  code/hash.py       →  reported_user_* files (detected bots)
        ↓
  code/user_listener.py → reported_user_tweets.txt
        ↓
  code/find_correlation.py → timeline data for MATLAB DTW

  Parallel: trends/get_trends.py → trends/collector.py → trends/parsing.py
        ↓
  Campaign_Detector.sh (4-phase pipeline)
        ↓
  CampaignDetection/ParsedData/campaigns.csv
```

## Execution Workflow

### Setup
1. Add Twitter API credentials (consumer key/secret, access token/secret) to:
   - `code/collector.py`
   - `code/user_listener.py`
   - `trends/collector.py`
   - `trends/get_trends.py`
2. Add target keywords to `keywords.txt` (one per line)

### Collection Phase (run simultaneously)
```bash
./BotsFinder(Debot).sh    # Launches 3 parallel bot detection instances
./Debot.sh 1              # Trend-based collection with auto-keyword enrichment
```

### Detection Phase
```bash
./Campaign_Detector.sh    # Runs full 4-phase analysis pipeline
```

Output: `CampaignDetection/ParsedData/campaigns.csv`

## Campaign_Detector.sh Phases

1. **Parse collected tweets** — `parse_1.py`, `parse_2.py`, `text_dynamics.py`
2. **Extract structured data & edges** — `parse_step1.py`, `parse_step2.py`, `*_edges.py`
3. **Build graphs & cluster** — `hashtags.py`, `mention.py`, `media.py`, `retweets.py`, `temporal_clusters.py`
4. **Ensemble & campaign identification** — `Dissimilarity_matrix.py`, `hierarchical_clustering.m` (MATLAB), `campaignsFinder.py`

## Dependencies

- **Python 2** (codebase uses `print` statements, `codecs` module patterns, Python 2 idioms)
- **Python libraries**: tweepy, igraph, pybloom, nltk, scikit-learn, codecs
- **MATLAB**: Required for `hierarchical_clustering.m`
- **Twitter API**: Developer account with streaming API access

## Code Conventions

- **Arguments**: Scripts use positional `sys.argv` parameters
- **CSV format**: Tab-separated (not comma), UTF-8 encoded via `codecs`
- **State files**: `is_done` (0=running, 1=finished), `new_tweet` (0/1), `in_file` (iteration number), `trendwriting.txt` (sync lock)
- **Directory hierarchy**: `data/w*/Night_*/Round_*/` for collected data
- **Cluster files**: Named `clstrs*ge_2.txt`
- **Graph clustering**: iGraph multilevel community detection
- **Similarity thresholds**: Jaccard ≥ 0.5 for edges and text similarity

## Important Warnings

- **Never commit Twitter API credentials.** They appear as placeholder variables in collector/listener scripts.
- **Backup files (`*~`)** exist throughout the repo — ignore them.
- **`trendwriting.txt`** is a synchronization semaphore between trend writing and collection processes. Do not delete or modify it manually during collection.
- **Long-running processes**: `Debot.sh` runs 100 rounds of collection. `trends/collector.py` listens for 3 hours (10,800 seconds) per round.
