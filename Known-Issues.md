### List and bugs that have been found here:

#### General:
- Time zones: Daylight savings messes up the calendar events from outlook/database, but manually adding events works correctly
- Generating recommendations is not sending the items to the selected date, only the current day
- If a selected day to add recommendations is empty it defaults to setting the day to the current date instead

#### Production:
- Environment variables still not working for GitHub pages
- When waiting for a server call the client will be on a unloaded home page even if they need to login 