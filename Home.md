Welcome to the tracs wiki!

# Usage
```
Usage: tracs [OPTIONS] COMMAND [ARGS]...

Options:
  -c, --configuration PATH  configuration area location
  -l, --library PATH        library location
  -v, --verbose             be more verbose when logging
  -d, --debug               enable output of debug messages
  -f, --force               forces operations to be carried out
  -p, --pretend             pretends to work, only simulates everything and
                            does not persist any changes
  --help                    Show this message and exit.

Commands:
  config    prints the current configuration
  download  downloads activities
  equip     Add equipment to an activity
  export    export activities/resources (experimental)
  fetch     fetches activity ids
  fields    prints information about fields that can be used for filtering
  group     groups activities
  link      creates links for downloaded resources of activities
  list      lists activities
  modify    modifies activities
  open      opens activities in an external application
  reimport  reimports activities
  rename    renames activities
  setup     application setup
  show      shows details about activities and resources
  tag       Tags activities
  unequip   Removes equipment from activities
  ungroup   reverts activity groupings
  untag     Removes tags from activities
  version   Displays the version number and exits.
```

# Available Commands
* [tag](https://github.com/fortysix2ahead/tracs/wiki/tag)
* [untag](https://github.com/fortysix2ahead/tracs/wiki/untag)
