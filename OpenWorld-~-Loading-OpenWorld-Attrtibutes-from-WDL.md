# Loading OpenWorld from WDL
Note: This feature is currently in the design stage. 

Subject to PR #1086, Classes can be stored and loaded from WDL files.
The code that converts a WDL file to a game with classes lives in the WDL module.


The following fields are slated to be supported:
-

## Example WDL File for OpenWorld Class


```
{
  "OPENWORLD": {
    "Itemspecs": [
      {
        "name": "ITEMSPEC1",
        "spawnchance": 0,
        "min": 0,
        "max": 0,
        "hash_handle": 0
      },
      {"...": "..."},
      {"...": "..."},
      {"...": "..."}
    ],
    "Roomspecs": [
      {
        "room_name": "room1",
        "short_desc": "room1 short",
        "long_desc": "room1 long",
        "num_rooms": 0,
        "items": ["item1", "item2", "item3"],
        "hash_handle": 0
      },
      {"...": "..."},
      {"...": "..."},
      {"...": "..."}
    ],
    "Gencontext": 
      {"open_paths": "_",
      "num_open_paths": 0,
      "level": 0,
      "hash_handle": 0
      },
    "Roomlevel": [
      {
        "room_name": "room1",
        "difficulty": 0,
        "hash_handle": 0
      },
      {"...": "..."},
      {"...": "..."},
      {"...": "..."}
    ],
    "Levelspec": {
      "num_thresholds": 0,
      "thresholds": [0,2, 3, 4]
    }
  }
}
```

This demonstrates a number of ...