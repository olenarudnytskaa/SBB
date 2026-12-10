# SBB Journey Planner

A simple journey planner for Swiss trains. It runs in the terminal and is written in Python with pandas.
Team project at ZHAW, Medical Informatics, spring semester 2026.

## What it can do

- Find **direct trains** from one station to another after a chosen time.
- If there is no direct train, find a **route with one change** in a big station (Zürich HB, Winterthur, Bern, Olten, Basel SBB, Luzern).
- Choose **how much time you need to change trains**: slow (15 min), normal (8 min) or fast (4 min).
- Show the **platforms** for departure, change and arrival.
- Show a small **train screen** that tells you if the change is easy, tight or critical.
- Understand short names, for example "zurich" → "Zürich HB".
- Check if the date and time you type are correct.

## Data

We use the open Swiss timetable data in **GTFS format**. These are big CSV files (about 3.4 million stop times).
The program downloads the data the first time and saves it, so the next start is faster.

## How to start

```bash
pip install pandas
python main.py
```

Run the tests:

```bash
python -m unittest test_planner.py
```

## Files

| File | What it does |
|---|---|
| `main.py` | Asks for stations, date, time and speed, then starts the search |
| `data_loader.py` | Downloads, saves and loads the timetable data with pandas |
| `station_manager.py` | Finds stations and platforms |
| `planner.py` | Searches for direct trains and routes with one change |
| `test_planner.py` | Unit tests with mock data |

## Try it

Some routes you can try:

| From | To | Example |
|---|---|---|
| Zürich | Winterthur | direct trains every few minutes |
| Zürich | Bern | direct trains, about 56 min |
| Zürich Seebach | Bern | one change in Zürich HB |

The program looks for a route with a change only if there is no direct train. In Switzerland many big stations have direct trains, so try a small station, like Zürich Seebach.

Write the station names like in the timetable, for example "Zürich HB" with "ü". Short names like "zurich", "basel" or "genf" also work.

## What does not work yet

- Most trains run every day, so the times are correct. But a few trains run only on weekdays or only on weekends. The program does not check the day yet, so sometimes it shows such a train on the wrong day. To fix this, we would need to use `calendar.txt` and `calendar_dates.txt` from the GTFS data.
- The timetable data is valid from 14.12.2025 to 12.12.2026.
- Routes with more than one change are not possible yet.

## Team

Ajeevana Rajakumar, Olivia Wittlin and Olena Rudnytska.
My role: developer, I wrote the code.
