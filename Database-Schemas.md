## Tables

\*\**value must be unique* 

Note: every MongoDB table has by default an `_id`, which will be omitted from these tables, unless we have one as a reference.

## `users` table:

### `UserSchema`:
| value           | type       | required | default |
| --------------- | ---------- | -------- | ------- |
| email**         | `String`   | `true`   | -       |  
| password        | `String`   | `true`   | -       |
| password_reset  | `String`   | `false`  | -       |
| first_name      | `String`   | `true`   | -       |
| last_name       | `String`   | `true`   | -       |
| join_date       | `Date`     | `true`   | -       |
| linkedIn_link   | `String`   | `true`   | `""`    |
| about           | `String`   | `true`   | `""`    |
| birthday        | `Date`     | `true`   | `""`    |
| stub_data       | `Boolean`  | `false`  | -       |
| friends         | `[String]` | `true`   | `[]`    |
| profile_picture | `String`   | `true`   | `""`    |
| exercises       | `ExerciseSchema`   | `true` | -       |
| calendar        | `[CalendarSchema]` | `true` | `[]`    |

Notes: 
 - stub_data: only used in the JSON files that have fakes users to avoid password encryption
 - password: is encrypted upon account creation and stored as such

### `ExerciseSchema`:

| value | type     |
| ----- | -------- |
| neck_flexion_and_extension | createRepsSchema(15),
| neck_retraction | createTimeRepsSchema(5,10),
| neck_rotation | createRepsSchema(20),
| on_the_ground_figure_four | createTimeRepsSchema(5,10),
| spinal_twist | createRepsSchema(15),
| shoulder_rolls | createRepsSchema(15),
| horizontal_abduction | createTimeRepsSchema(10,5),
| seated_lower_back | createTimeRepsSchema(5,20),
| wrist_rolls | createRepsSchema(25),
| finger_to_palm | createTimeRepsSchema(5,5),
| squats | createRepsSchema(10),
| lunges | createRepsSchema(5),
| jumping_jacks | createRepsSchema(20),
| push_ups | createRepsSchema(5),
| walks | createTimeSchema(600),
| meditation | createTimeSchema(300),
| sun_exposure | createTimeSchema(300),
| standing_at_work | createRepsSchema(1200),
| posture_reminder | createRepsSchema(5),

Notes:
- The values are our default values set
- Time is in seconds
- Each item follows this trend 
```js
id: { type: Number },
name: { type: String },
values: { // either one or both of these
  time: { type: Number, default: time },
  reps: { type: Number, default: reps },
},
isEnabled: { type: Boolean, default: true }
```

### `CalendarSchema` schema:

| value       | type      | required | default |
| ----------- | --------- | -------- | ------- |
| title       | `String`  | `true`   | -       |
| start       | `Date`    | `true`   | -       |
| end         | `Date`    | `true`   | -       |
| isExercise  | `Boolean` | `true`   | `false` |
| hasOccurred | `Boolean` | `true`   | `false` |

## `notifications` table:

### `NotificationsSchema`:

| value       | type      | required | default |
| ----------- | --------- | -------- | ------- |
| userId      | `ref: 'user'` | `true`   | -       |
| email       | `String`  | `true`   | -       |
| title       | `String`  | `true`   | -       |
| message     | `String`  | `true`   | -       |
| hasAccept   | `Boolean` | `true`   | `false` |
| acceptType  | `String`  | `false`  | -       |
| isRead      | `Boolean` | `true`   | `false` |
