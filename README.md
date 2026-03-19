# c-movie-database
A command-line movie database system in C with dynamic memory allocation, file persistence, and search 
The program allows users to store, search, insert, and delete movie records using dynamic memory and file handling.

## Features

- Load movie data from file (`text.txt`)
- Insert new movies
- Delete movies by ID
- Search movies by:
  - Title
  - Director surname
- Sort movies (by director + title)
- Save updated data back to file

## Data Structure

Each movie contains:
- ID
- Title
- Director (name & surname)
- Release date (day, month, year)

## How It Works

1. Reads movie data from a text file
2. Stores records dynamically in memory
3. Provides a menu-based interface
4. Writes updated data back to file on exit
--- Each movie is stored like:
  ID
  Title
  Director Name
  Director Surname
  Day
  Month
  Year
