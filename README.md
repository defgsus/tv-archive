# Archive of TV-shows

Scraped directly from a german webpage, started at about mid-January 2023.

[webapp on github.io](https://defgsus.github.io/tv-archive/)

TV is not as important anymore but still, archiving the decisions of which programs to run at what time
becomes another puzzle piece in the revelation of mind-control.. 

Data is stored in [docs/data/YEAR/MONTH/YEAR-MONTH-DAY.ndjson](docs/data/) files. 
Each entry looks like this:

```python
{
  "id": "181043890", 
  "url": "https://www.hoerzu.de/tv-programm/south-park-kohle-an-den-chefkoch/bid_181043890/", 
  "channel": "Comedy Central", 
  "title": "South Park", 
  "date": "2023-01-17T05:15:00",    # probably Europe/Berlin timezone 
  "length": 25,                     # minutes 
  "sub_title": "Serie", 
  "genre": "Erwachsenen-Animationsserie", 
  "description": null,
  "season": 2, 
  "episode": 14, 
  "year": 1998, 
  "countries": ["USA"],
}
```

## Statistics

**210** channels, **5,789,616** programs, **4,009,504** hours playtime between **2023-01-17** and **2026-12-04**


### playtime per genre (top 30)

    1,103,524.6h 27.52% Serie
    551,144.5h   13.75% Magazin
    527,395.5h   13.15% Dokumentation
    375,560.8h   9.37%  Spielfilm
    328,495.0h   8.19%  Show
    325,284.1h   8.11%  Sport
    287,044.0h   7.16%  Werbung
    212,528.2h   5.30%  Nachrichten
    85,720.6h    2.14%  Musik
    76,539.4h    1.91%  Reportage
    44,984.8h    1.12%  Verschiedenes
    23,803.6h    0.59%  Wetter
    11,167.4h    0.28%  Programmende
    10,685.5h    0.27%  Bericht
    9,737.6h     0.24%  Event
    9,515.0h     0.24%  E-Sport
    8,872.3h     0.22%  Videoclip
    7,432.9h     0.19%  Kurzfilm
    3,541.9h     0.09%  *unknown*
    2,045.6h     0.05%  Verkaufsshow
    353.9h       0.01%  Eishockey
    299.8h       0.01%  Judo
    257.0h       0.01%  Darts
    232.8h       0.01%  Handball
    219.5h       0.01%  Dokureihe
    212.4h       0.01%  Leichtathletik
    190.7h       0.00%  Gespräch
    169.7h       0.00%  Erotikfilm
    157.3h       0.00%  Fußball
    147.0h       0.00%  Wirtschaftsmagazin
