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

**211** channels, **5,823,519** programs, **4,034,416** hours playtime between **2023-01-17** and **2026-12-10**


### playtime per genre (top 30)

    1,110,637.9h 27.53% Serie
    554,123.2h   13.73% Magazin
    530,769.8h   13.16% Dokumentation
    378,408.1h   9.38%  Spielfilm
    330,419.0h   8.19%  Show
    328,028.1h   8.13%  Sport
    288,392.8h   7.15%  Werbung
    213,674.0h   5.30%  Nachrichten
    86,146.9h    2.14%  Musik
    77,019.8h    1.91%  Reportage
    45,215.6h    1.12%  Verschiedenes
    23,905.5h    0.59%  Wetter
    11,167.4h    0.28%  Programmende
    10,757.3h    0.27%  Bericht
    9,781.9h     0.24%  Event
    9,515.0h     0.24%  E-Sport
    8,939.5h     0.22%  Videoclip
    7,446.4h     0.18%  Kurzfilm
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
