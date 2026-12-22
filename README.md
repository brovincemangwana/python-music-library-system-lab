# Music Library System

A Python `Song` class that stores each song's name, artist and genre, and tracks statistics across all songs.

## Features

- Counts the total number of songs
- Lists unique genres and artists
- Counts songs per genre and per artist

## Setup

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install pytest
```

## Usage

From the `lib` folder, start `python3`:

```python
from song import Song

Song("Halo", "Beyonce", "Pop")
print(Song.count)        # 1
print(Song.genre_count)  # {'Pop': 1}
```

## Tests

Run `pytest` from the project root.

![All tests passing](screenshot.png)
