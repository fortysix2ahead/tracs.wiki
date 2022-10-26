# Usage
```
Usage: tracs tag [OPTIONS] [FILTERS]...

  Tags activities

Options:
  -t, --tag TEXT  tag to add to an activity  [required]
  --help          Show this message and exit.
```

# Description
Assigns a tag to activities.

# Examples
Tagging an activity with the id 100 with the tag `race`:
```
tracs tag -t race id:100
```

Tagging all activities taken place in July 2022 with the tag `summer`:
```
tracs tag -t summer date:2022-07
```
