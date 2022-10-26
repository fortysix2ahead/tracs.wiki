
# Usage
```
Usage: tracs config [OPTIONS]

  prints the current configuration

Options:
  --help  Show this message and exit.
```

# Examples

```
tracs config
```

Sample Output:
```
Locations
                                   ╷
  configuration dir                │ PosixPath('/Users/user/com.github.tracs.data')
  configuration file               │ PosixPath('/Users/user/com.github.tracs.data/config.yaml')
  state file                       │ PosixPath('/Users/user/com.github.tracs.data/state.yaml')
╶──────────────────────────────────┼────────────────────────────────────────────────────────────────────────────╴
  library                          │ PosixPath('/Users/user/com.github.tracs.data')
  database dir                     │ PosixPath('/Users/user/com.github.tracs.data/db')
╶──────────────────────────────────┼────────────────────────────────────────────────────────────────────────────╴
  Bike Citizens activities:        │ PosixPath('/Users/user/com.github.tracs.data/db/bikecitizens')
  Empty Sample Service activities: │ PosixPath('/Users/user/com.github.tracs.data/db/empty')
  Local activities:                │ PosixPath('/Users/user/com.github.tracs.data/db/local')
  Polar Flow activities:           │ PosixPath('/Users/user/com.github.tracs.data/db/polar')
  Strava activities:               │ PosixPath('/Users/user/com.github.tracs.data/db/strava')
  Waze activities:                 │ PosixPath('/Users/user/com.github.tracs.data/db/waze')
╶──────────────────────────────────┼────────────────────────────────────────────────────────────────────────────╴
  plugins dir                      │ []
  overlay dir                      │ PosixPath('/Users/user/com.github.tracs.data/db/overlay')
                                   ╵
Configuration
debug: no
fetch_from: 2000
force: no
library:
testmode: no
verbose: no
db:
    cache: yes
    cache_size: 1000
formats:
    locale: de
    date: medium
    datetime: medium
    time: medium
    timedelta: short
    list:
        dst: id name type localtime duration distance
        loc: id name localtime location_place location_city location_state location_country route
        default: id name type localtime uids
    show:
        default: id name type localtime time localtime_end time_end duration distance equipment tags uids
        loc: id name localtime location_place location_city location_state location_country route
        all:
plugins:
    bikecitizens:
        username: abc
        password: abc
    polar:
        username: abc
        password: abc
    strava:
        password: abc
        username: abc
        client_id: 1000
        client_secret: 0000000000000000000000000000000000000000
    waze:
        field_size_limit: 500000
    empty:
        enabled: no
    local:
pretend: no
filters:
    default:

State
plugins:
    local:
        last_fetch:
        last_download:
    strava:
        last_download: '2022-10-01T06:54:08.360444+00:00'
        last_fetch: '2022-10-01T06:53:45.523496+00:00'
        expires_in: 21600
        expires_at: 1600000000
        token_type: Bearer
        refresh_token: 0000000000000000000000000000000000000000
        access_token: 0000000000000000000000000000000000000000
    polar:
        last_fetch: 
        last_download: 
    bikecitizens:
        last_fetch: 
        last_download: 
    waze:
        last_fetch: 
        last_download: 
        fetch:
            takeouts:
    empty:
        last_fetch:
```
