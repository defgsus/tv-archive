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

**211** channels, **5,913,567** programs, **4,100,826** hours playtime between **2023-01-17** and **2026-12-26**


### playtime per genre (top 30)

    1,129,071.8h 27.53% Serie
    561,709.0h   13.70% Magazin
    540,127.4h   13.17% Dokumentation
    386,814.7h   9.43%  Spielfilm
    335,764.6h   8.19%  Show
    335,094.8h   8.17%  Sport
    291,904.7h   7.12%  Werbung
    216,571.1h   5.28%  Nachrichten
    87,337.4h    2.13%  Musik
    78,194.4h    1.91%  Reportage
    45,827.3h    1.12%  Verschiedenes
    24,183.3h    0.59%  Wetter
    11,167.4h    0.27%  Programmende
    10,888.9h    0.27%  Bericht
    9,930.3h     0.24%  Event
    9,515.0h     0.23%  E-Sport
    9,134.0h     0.22%  Videoclip
    7,522.4h     0.18%  Kurzfilm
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
