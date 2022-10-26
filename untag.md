# Usage
```
Usage: tracs untag [OPTIONS] [FILTERS]...

  Removes tags from activities

Options:
  -t, --tag TEXT  tag to remove from an activity  [required]
  --help          Show this message and exit.
```

# Description
Removes a tag from activities.

# Examples
Removes the tag `race` from an activity with the id 100:
```
tracs untag -t race id:100
```

Removes the tag `summer` from all activities taken place in July 2022:
```
tracs untag -t summer date:2022-07
```
