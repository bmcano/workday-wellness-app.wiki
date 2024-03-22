# JSON Stub Testing
*WIP - situations will be added as new features are implemented*

For both the Users and Statistics tables, we have 50 fake users, mostly for the sake of populating a database for testing purposes.
Most of these stubs will be defaults, and only some will have the different scenarios listed.
The subsections in each table will identify the different stub files and what their purpose is.

## Users

The two main users for the demo will be:
- `john@example.com`: Will act as the default brand new user with all default attributes
- `alice@example.com`: Will act as an active user that has all their preferences set and up to date


### Calendars
`../db/stub_data/calendars/calendars_{xy}.json`
- `calendars_00.json` - Empty calendar
- `calendars_01.json` - "Synced" Outlook calendar (for current month), but no exercises

### Exercises
`../db/stub_data/exercises/exercises_{xy}.json`
- `exercises_00.json` -
- `exercises_00.json` -
- `exercises_00.json` -
- Preferences are all defaults
- Preferences have some items enabled/disabled
- Preferences have some modified values 
- Preferences have all items disabled

### Friends
- User with no friends
- User with one friend
- User with many friends

## Statistics

# Unit Testing
*will add details about unit testing once it is utilized*