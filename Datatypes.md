### User
| Name        | Type           | Description  |
| ------------- |-------------| -----|
| id | Integer | 
| name | String | 
| slug | String | the vanity url, if set
| avatar | Object | contains references to `large`, `medium`, `small`, and `thumb` images of the user's profile picture
| urls | Object | contains references to related web and api urls
| location | Location object | contains geolocation data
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
| *backed_projects* | Projects | A list of projects you've backed 
| *starred_projects* | Projects | A list of projects you've backed

### Project
| Name        | Type           | Description  |
| ------------- |-------------| -----|
| id | Integer
| name | String
| slug| | String
| blurb | String
| goal | Float
| pledged| Float
| state | String | a string of 'live', 'successful', or 'failed'
| currency | String | ISO code of the currency type
| currency_symbol | String
| deadline | Datetime
| state_changed_at | Datetime | when the project met it's goal?
| photo | Object | contains references to `full`, `med`, `small` and `little` images for the project
| creator| User | a User object of the creator.
| location | Location 
| urls | Object | contains references to related web and api urls
| is_starred | Boolean | true if starred by the authenticated user
| is_backing | Boolean | true if backed by the authenticated user
| launched_at | Datetime
| updated_at | Datetime
| country | String | ISO Code of the country the project is from
| video | Object | contains height, width, and links to different formats of the video.
| backers_count | Integer
| friends | Users | Probably an array of authenticated user's friends that have backed this too?
| country_short_name | String
| country_long_name | String 
| comments_count | Integer
| updates_count | Integer
| last_update_published_at | Datetime
| rewards | Rewards | A list of all the Rewards available for this project
| embed | | Object | An object with a `card` containing HTML for an iFrame.

### Category
| Name        | Type           | Description  |
| ------------- |-------------| -----|
| id | Integer | 
| name | String |
| position | Integer | 
| projects_count | Integer |
| urls | Object | contains references to related web and api urls
| parent_id | Integer |
| parent | Object | Parent category