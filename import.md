# Usage
```
Usage: tracs import [OPTIONS] [SOURCES]...

  imports activities

Options:
  -sd, --skip-download  skips download of activities
  -sl, --skip-link      skips linking of downloaded activities
  --help                Show this message and exit.
```

# Examples
Importing activities from Polar Flow:
```
tracs import polar
```

Importing activities from Polar Flow and Strava:
```
tracs import polar strava
```
