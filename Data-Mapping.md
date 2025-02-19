Data mappings tell Orpheus how to use your scouting and pit scouting data.
This is a JSON file that you will need to create each year for your new data.

If you are unfamiliar with JSON, I suggest reading the first few sections of [this article](https://stackoverflow.blog/2022/06/02/a-beginners-guide-to-json-the-data-format-for-the-internet/) (Up until the start of "Using JSON files in JavaScript").

Here is an example of an empty mapping:
```json
{
  "team": {
    "key": "",
    "format": ""
  },
  "match": {
    "number_key": "",
    "scouter_name_key": "",
    "notes": ""
  },
  "mapping_version": 1,
  "constants": {

  },
  "data": {

  },
  "pit_scouting": {
    "team": {
      "key": "",
      "format": ""
    },
    "image": [],
    "page": {

    },
    "data": {

    }
  },
  "ignore": [""]
}
```

## 1. Terminology
Key - The name, or field in your data. For example, if your pit scouting data has a question titled "Drivetrain", the key in your output csv or json file would likely also be "Drivetrain"

## 2. Team

```json
"team": {
  "key": "",
  "format": ""
}
```
Put the key in which the team is stored inside the "key".

There are a few options for format. These are case sensitive.
| Value | What does it do? |
| --- | --- |
| frc# | The team number preceded by `frc`, for example `frc4915` |
| name | The team name, for example 'Spartronics'. This is not recommended but is an option if you want to use it for some reason. It will not work if TheBlueAlliance API is disabled. |
| Number or # | The team's number, for example, `4915`. If the format key/value pair is omitted from the mapping, this will be the default. |

## 3. Match

There are three fields in this section, but only one is required.
```json
"match": {
  "number_key": "",
  "scouter_name_key": "",
  "notes": ""
}
```

The only required field is "number_key", which tells Orpheus the key for the match number in the scouting data.
Then, "scouter_name_key" is the name for whoever has scouted that match. If included, this will let you see in the team comments who has scouted each match so you can talk to them more.
"notes" is also optional, for the key of the note or comments for that match.

## 4. Mapping Version
Set key `mapping_version` to 1.

## 5. Constants

## 6. Data

## 7. Pit scouting
### 7.1 Team
### 7.2 Image
### 7.3 Page
### 7.4 Data

## 8. Ignore