## Tables

We utilized MongoDB as our database

Note: every MongoDB table has by default an `_id`, which will be omitted from these tables, unless we have one as a reference.

Below we show the schemas of each table we have

## `users` table:

```js
{
    email:           { type: String, required: true, unique: true },
    password:        { type: String, required: true },
    password_reset:  { type: String, required: false },
    first_name:      { type: String, required: true },
    last_name:       { type: String, required: true },
    join_date:       { type: Date, required: true },
    linkedIn_link:   { type: String, default: "" },
    about:           { type: String, default: "" },
    birthday:        { type: Date, default: "" },
    stub_data:       { type: Boolean, required: false },
    friends:         { type: [String], default: [] },
    profile_picture: { type: String, default: "" },
    exercises:       ExercisesSchema,
    calendar:        { type: [CalendarSchema], default: [] }
}
```

Notes: 
 - stub_data: only used in the JSON files that have fakes users to avoid password encryption
 - password: is encrypted upon account creation and stored as such

### `ExerciseSchema`:

```js
{
    // stretches
    neck_flexion_and_extension: createRepsSchema(15),
    neck_retraction: createTimeRepsSchema(5,10),
    neck_rotation: createRepsSchema(20),
    on_the_ground_figure_four: createTimeRepsSchema(5,10),
    spinal_twist: createRepsSchema(15),
    shoulder_rolls: createRepsSchema(15),
    horizontal_abduction: createTimeRepsSchema(10,5),
    seated_lower_back: createTimeRepsSchema(5,20),
    wrist_rolls: createRepsSchema(25),
    finger_to_palm: createTimeRepsSchema(5,5),
    // exercises
    squats: createRepsSchema(10),
    lunges: createRepsSchema(5),
    jumping_jacks: createRepsSchema(20),
    push_ups: createRepsSchema(5),
    walks: createTimeSchema(600),
    // misc
    meditation: createTimeSchema(300),
    sun_exposure: createTimeSchema(300),
    standing_at_work: createRepsSchema(1200),
    posture_reminder: createRepsSchema(5),
}
```
Notes:
- The values are our default values set
- Time is in seconds
- Each item follows this trend 
```js
{
    id:        { type: Number },
    name:      { type: String },
    values:    { // either one or both of these
        time:  { type: Number, default: time },
        reps:  { type: Number, default: reps },
    },
    isEnabled: { type: Boolean, default: true }
}
```

### `CalendarSchema` schema:

```js
{
    title:       { type: String, required: true },
    start:       { type: Date, required: true },
    end:         { type: Date, required: true },
    isExercise:  { type: Boolean, default: false },
    hasOccurred: { type: Boolean, default: false }
}
```
## `achievements` table:

```js
{
    email:            { type: String, required: true, unique: true },
    MadeFriend:       { type: Boolean, required: true },
    OneDayStreak:     { type: Boolean, required: true },
    TenDayStreak:     { type: Boolean, required: true },
    HundredDayStreak: { type: Boolean, required: true },
    OneDayEx:         { type: Boolean, required: true },
    TenDayEx:         { type: Boolean, required: true },
    HundredDayEx:     { type: Boolean, required: true }
}
```

## `notifications` table:

```js
{
    userId:     { type: mongoose.Schema.Types.ObjectId, ref: 'users', required: true },
    email:      { type: String, required: true },
    title:      { type: String, required: true },
    message:    { type: String, required: true },
    hasAccept:  { type: Boolean, default: false },
    acceptType: { type: String, default: "" },
    isRead:     { type: Boolean, default: false },
    other:      { type: String, required: false }
}
```

## `privacies` table:

```js
{
    email:         { type: String, required: true, unique: true },
    publicProfile: { type: Boolean, default: true },
    birthday:      { type: Boolean, default: true },
    about:         { type: Boolean, default: true },
    linkedinLink:  { type: Boolean, default: true },
    status:        { type: Boolean, default: true },
    achievements:  { type: Boolean, default: true },
}
```

## `schedules` table:

```js
{
    email:           { type: String, required: true, unique: true },
    monday_start:    { type: String, default: "08:00" },
    monday_end:      { type: String, default: "17:00" },
    tuesday_start:   { type: String, default: "08:00" },
    tuesday_end:     { type: String, default: "17:00" },
    wednesday_start: { type: String, default: "08:00" },
    wednesday_end:   { type: String, default: "17:00" },
    thursday_start:  { type: String, default: "08:00" },
    thursday_end:    { type: String, default: "17:00" },
    friday_start:    { type: String, default: "08:00" },
    friday_end:      { type: String, default: "17:00" },
}
```

## `statistics` table:

```js
{
    email:         { type: String, required: true, unique: true },
    full_name:     { type: String, required: true },
    streak:        { type: Number, default: 0 },
    lastCompleted: { type: Date, default: null },
    completed: {
        amount:    { type: Number, default: 0 },
        exercises: [
            {
                exercise:  { type: String },
                timestamp: { type: Date }
            }
        ]
    }
}
```

## `status` table:

```js
{
    userId:    { type: mongoose.Schema.Types.ObjectId, ref: 'users', required: true },
    email:     { type: String, required: true },
    name:      { type: String, required: true },
    status:    { type: String, required: true },
    timestamp: { type: Date, required: true }
}
```
