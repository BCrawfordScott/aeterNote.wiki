# HTML 
* `GET / StaticPagesController#root` Logged in ? Main Notes Page : Homepage

# API Endpoints 

### Users
* `POST / api/users` Create new

### Sessions 
* `POST / api/sessions` Log in 

* `DELETE / api/sessions` Log out 

### Notes 
* `GET / api/notes` All Notes from current user

* `GET / api/note/:id` Current Note for main page/editing

* `POST / api/notes` Create new

* `PATCH / api/note/:id` Edit/save current note

* `DELETE / api/note/:id` Delete selected

### NoteBooks
* `GET / api/notebooks` All Notebooks from current user

* `POST / api/notebooks` Create new Notebook

* `PATCH / api/notebook/:id` Edit/save selected notebook

* `DELETE / api/notebook/:id` Delete selected

### Tags
* `POST / api/tags` Create new tag

* `PATCH / api/tag/:id` Edit/save selected tag

* `DELETE / api/tag/:id` Delete selected

## FrontEnd Routes
* `/` Default homepageonly renders if not signed in 
  *  Link to ---> Signup
  *  Link to ---> Login
* `/login` redirect ---> `/notes`
* `/signup` redirect ---> `/notes`
* `/notes` redirect ---> `/notes/:id`
* `/notes/:id` Main page: displays notes index as well as current note
  *  Link to ---> `/notebooks`
  *  Link to ---> `/tags`

* `/notebooks` Notebook index
  *  Link to ---> `/notes/:id`
* `/tags` Tags index
  * Link to ---> `/notes`
