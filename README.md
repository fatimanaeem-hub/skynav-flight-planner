# SkyNav: Flight Route Planner

A C++ program that finds, compares, and books flights between cities, with a map of the routes drawn in SFML.

![Route map](images/route_map.png)

Semester 3 group project, FAST NUCES Islamabad.

**Stack:** C++, SFML 2

## Features

- Search direct flights by origin, destination, and date
- Find connecting flights with valid layovers
- Find the shortest or cheapest route with Dijkstra's algorithm
- Book flights, and hotels for long layovers
- See cities and routes on a map

## Data structures

Most of the program's data structures are written from scratch:

- **Graph** of cities and flights, stored as linked lists
- **Queue** for layover paths and bookings
- **Stack** and visited list for depth-first search

## Run it

Needs a C++17 compiler and SFML 2 (the code does not support SFML 3).

```bash
g++ -std=c++17 main.cpp -o skynav -lsfml-graphics -lsfml-window -lsfml-system
./skynav
```

Run it from this folder so it can find the data files. For city names on the map, put a font file named `arial.ttf` in the same folder.

The map opens in a window and the menu runs in the terminal. Enter dates as `DD-MM-YYYY`, for example `01-12-2019`.

## Data files

- `Flights.txt`: 104 sample flights
- `HotelCharges_perday.txt`: hotel price per city
