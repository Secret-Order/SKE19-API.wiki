## `students`
Lists all students in SKE19, with English/Thai names, Email and Instagram ID.

Sample Output:
```json
{
   "students": {
       "6410xxxxx": {
          "firstnameEN": "",
          "lastnameEN": "",
          "nickEN": "",
          "firstnameTH": "",
          "lastnameTH": "",
          "nickTH": "",
          "email": "",
          "instagram": ""
       },
       ...
   }
}
```

## `student/:id`
Returns information of a specific student with student ID as query.

Returns `404` when no student of the `:id` is found.

Returns `500` when no `:id` is provided.

Sample Output:
```json
{
   "firstnameEN": "",
   "lastnameEN": "",
   "nickEN": "",
   "firstnameTH": "",
   "lastnameTH": "",
   "nickTH": "",
   "email": "",
   "instagram": ""
}