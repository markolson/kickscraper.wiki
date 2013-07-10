### User
| Name        | Type           | Description  |
| ------------- |-------------| -----|
| id | Integer | 
| name | String | 
| slug | String | the vanity url, if set
| avatar | Object | contains references to `large`, `medium`, `small`, and `thumb` images of the user's profile picture
| urls | [[User Urls | User-Urls]] | contains references to related web and api urls
| location | [[Location | Location]] | contains geolocation data
| biography| String 
| backed_projects_count | Integer
| created_projects_count | Integer
| unread_messages_count | Integer
| unanswered_surveys_count | Integer
| starred_projects_count | Integer
| social | Boolean | Not sure what this is for! Maybe if the user has an FB profile linked?
| updated_at | DateTime
| created_at | DateTime
| notifiy_*  | Boolean | Lots of notification options for the mobile app
| *backed_projects* | [[Projects | Project]] | A list of projects you've backed 
| *starred_projects* | [[Projects | Project]] | A list of projects you've backed
| category_wheel | [[Category Wheel | Category-Wheel]] | That 'Trivial Pursuits' style wheel on your profile