## Tables

\*\**value must be unique* 

### `users` table:
| value      | type       | required |
| ---------- | ---------- | -------- |
| _id**      | 'Object'   | true     |
| email**    | `String`   | true     |
| password   | `String`   | true     |
| first_name | `String`   | true     |
| last_name  | `String`   | true     |
| stub_data  | `Boolean`  | false    |
| friends    | `[String]` | true     |
| profile_picture | `String` | true   |

Notes: 
 - stub_data: only used in the JSON files that have fakes users to avoid password encryption
 - password: is encrypted upon account creation and stored as such
 - friends: is a list of the emails of other users
 - profile_picte: is a base64 encoding of an image that is uploaded, this does have a default value
