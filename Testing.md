# JSON Stub Testing
*WIP - situations will be added as new features are implemented*

For both the Users and Statistics tables, we have 50 fake users, mostly for the sake of populating a database for testing purposes.
Most of these stubs will be defaults, and only some will have the different scenarios listed.
The subsections in each table will identify the different stub files and what their purpose is.

## Users

The two main users for the demo will be:
- `john@example.com`: Will act as the default brand new user with all default attributes
- `alice@example.com`: Will act as an active user that has all their preferences set and up to date

With how the seeding script is setup, we have separate files we read in for the following attributes:
- Calendar
- Exercises
- Friends

### Calendars
`../db/stub_data/calendars/calendars_{xy}.json`
- `calendars_00.json` - Empty calendar
- `calendars_01.json` - "Synced" Outlook calendar (for current month), but no exercises

### Exercises
`../db/stub_data/exercises/exercises_{xy}.json`
- `exercises_00.json` - Preferences are all defaults
- `exercises_01.json` - Preferences have some items enabled/disabled
- `exercises_02.json` - Preferences have some modified values 
- `exercises_03.json` - Preferences most items disabled

### Friends
`../db/stub_data/friends/friends_{xy}.json`
- `friends_00.json` - No friends
- `friends_01.json` - One friend (Bob)
- `friends_02.json` - Two friends (Alice, Emma)
- `friends_03.json` - Ten friends (...)
- `friends_04.json` - One friend (Emma)

## Statistics

With how the seeding script is setup, we have separate files we read in for the following attributes:
- Completed

In the main `statistics.json` file we randomly give streak values to people and randomly assign completed exercises to people just for the sake of populating a leaderboard.

### Statistics
`../db/stub_data/statistics/statistics_{xy}.json`
- `statistics_00.json` - 0 completed
- `statistics_01.json` - 1 completed
- `statistics_02.json` - 5 completed
- `statistics_03.json` - 10 completed
- `statistics_04.json` - 25 completed

## Schedule 

In the main `schedules.json` file we set only a few schedules just because there's only a few cases to test

- `john@example.com`: No set schedule, is just the defaults
- `alice@example.com`: Has a slightly modify consistent schedule
- `bob@example.com`: Has a consistent modified schedule, with Fridays off
- `emma@example.com`: Has a random work schedule
- `mike@example.com`: Has a schedule where his start times occur after end times

## Status

In the main `status.json` file we have a few different users showing statuses
- `john@example.com`: No status
- `alice@example.com`: Has her own, and then a friend has one
- `bob@example.com`: Has multiple statuses, only shows the most recent one
- `emma@example.com`: Has a few friends with statuses

# Unit Testing
Files in the `../src/util/` directory will all have a test file to test all the functions.

**Note:** not every function can be properly tested, the likely reason will be the inability to mock a `Date` object with current time.