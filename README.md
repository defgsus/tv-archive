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

**211** channels, **5,951,520** programs, **4,129,679** hours playtime between **2023-01-17** and **2027-01-02**


### playtime per genre (top 30)

    1,136,561.9h 27.52% Serie
    564,625.6h   13.67% Magazin
    544,446.2h   13.18% Dokumentation
    391,540.4h   9.48%  Spielfilm
    338,093.5h   8.19%  Sport
    338,053.8h   8.19%  Show
    293,351.9h   7.10%  Werbung
    217,604.5h   5.27%  Nachrichten
    87,895.6h    2.13%  Musik
    78,590.9h    1.90%  Reportage
    46,128.1h    1.12%  Verschiedenes
    24,302.7h    0.59%  Wetter
    11,167.4h    0.27%  Programmende
    10,951.8h    0.27%  Bericht
    10,007.5h    0.24%  Event
    9,515.0h     0.23%  E-Sport
    9,205.1h     0.22%  Videoclip
    7,569.4h     0.18%  Kurzfilm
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
