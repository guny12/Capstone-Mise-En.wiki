### `/`
#### Home Page/Create Event
* Anyone can create a Event 
  * `GET /`
___

### `/lists`
#### Lists Summary Page
This page displays the home page with all active projects that are associated with the logged-in user
- `GET /lists`

### `/lists/:id`
#### Displays Tasks of current List
This page displays the current tasks for List(id)
- `GET /lists/:id`
- `POST /lists/:id` //deletes List(id), redirects to /lists

### `/tasks/:id`
#### Task page of Task(id)
This page displays the current tasks of Task {id} and associated notes
- `GET /tasks/:id`

