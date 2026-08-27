# Dataset Metadata — MovieLens Latest Full

## Source
- **Provider**: GroupLens Research (University of Minnesota)
- **Download URL**: https://grouplens.org/datasets/movielens/latest/
- **Direct Download**: https://files.grouplens.org/datasets/movielens/ml-latest.zip

## Files (NOT included in this repo — too large for GitHub)

| File | Size | Description |
|------|------|-------------|
| `genome-scores.csv` | ~521 MB | Tag relevance scores per movie (27M rows) |
| `genome-tags.csv` | ~18 KB | Tag vocabulary (1,128 tags) |
| `tags.csv` | ~85 MB | User-generated tags per movie |
| `links.csv` | ~1.9 MB | Movie ID mapping (IMDB, TMDB) |
| `ratings.csv` | (in ml-latest/) | User ratings (33M rows, 330K users, 86K movies) |
| `movies.csv` | (in ml-latest/) | Movie metadata (title, genres) |

## Column Reference

### genome-scores.csv
```
movieId, tagId, relevance
```
- `movieId`: Movie identifier
- `tagId`: Tag identifier (maps to genome-tags.csv)
- `relevance`: Score [0.0, 1.0] — how relevant the tag is to the movie

### genome-tags.csv
```
tagId, tag
```
- `tag`: Tag text description

### ratings.csv
```
userId, movieId, rating, timestamp
```
- `rating`: 0.5 to 5.0 (half-star increments)
- `timestamp`: Unix timestamp

### movies.csv
```
movieId, title, genres
```

## How to Download

```bash
# Option 1: Direct wget
wget https://files.grouplens.org/datasets/movielens/ml-latest.zip
unzip ml-latest.zip

# Option 2: Python
import urllib.request
urllib.request.urlretrieve(
    "https://files.grouplens.org/datasets/movielens/ml-latest.zip",
    "ml-latest.zip"
)
```

## Citation
> F. Maxwell Harper and Joseph A. Konstan. 2015.
> The MovieLens Datasets: History and Context.
> ACM Transactions on Interactive Intelligent Systems (TiiS) 5, 4: 37:1–37:19.
> DOI: https://doi.org/10.1145/2827872
