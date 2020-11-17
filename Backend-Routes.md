## `users`
* `GET /api/users` - users information and display of all the features
* `POST /api/users` - sign up
## `session`
* `POST /api/session` - log in
* `POST /api/session` - log out
## `notebooks`
* `GET /api/notebooks` - display all the notebooks
* `GET /api/notebooks/:id` - display a specific notebook
* `POST /api/notebooks` - create a notebook
* `PATCH /api/notebooks/:id` - edit a notebook
* `DELETE /api/notebooks/:id` - remove a notebook

## `notes`
* `GET /api/notes` - display all the notes
* `GET /api/notes/:id` - display a specific note
* `POST /api/notes` - create a note
* `PATCH /api/notes/:id` - edit a note
* `DELETE /api/notes/:id` - remove a note


## `tags`
* `GET /api/notes/tags` - display all the tags
* `GET /api/notes/tags/:id` - display a specific tag
* `POST /api/notes/tags` - create a tag
* `PATCH /api/notes/tags/:id` - edit a tag
* `DELETE /api/notes/tags/:id` - remove a tag

*question: difference b/w frontend routing and backend routing
