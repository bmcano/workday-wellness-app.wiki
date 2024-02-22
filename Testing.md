# JSON Stub Testing
*WIP - situations will be added as new features are implemented*

All information relating to the specific data seeded and how to find the different scenarios will be found in the `stubs.json` file [here](https://github.com/bmcano/workday-wellness-app/blob/main/db/stub_data/stubs.json).

## Users

There will be a lot of fake user data that will be seeded into the database, most of which are just default new user cases for the sake of populating for the demo.

The two main users for the demo will be:
- `john@example.com`: Will act as the default brand new user with all default attributes
- `alice@example.com`: Will act as an active user that has all their preferences set and up to date

The following sections will highlight the different situations that would be good to view for testing various features

### Calendars
- Empty calendar
- "Synced" Outlook calendar (light schedule) but no exercise events added
- "Synced" Outlook calendar (busy schedule) but no exercise events added
- "Synced" Outlook calendar and exercise recommendations (at the various levels of intensity - *WIP*)
- Only exercise events on the calendar

### Exercises Preferences
- Preferences are all defaults
- Preferences have some items enabled/disabled
- Preferences have some modified values 
- Preferences have all items disabled

### Friends
- User with no friends
- User with one friend
- User with many friends

### Profile
- Default profile picture
- A custom uploaded profile picture

# Unit Testing
*will add details about unit testing once it is utilized*