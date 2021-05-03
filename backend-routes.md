## # Back-End Routes

### ## Notes
 - `GET api/notebooks/:id/notes`=> Returns a JSON object with all the notes in a specific notebook belonging to the logged-in user
 - `GET api/notebooks/:id/notes/:id`=> Returns a JSON object with the specific note that the logged-in user has selected
 - `PATCH api/notebooks/:id/notes/:id`=> This allows the logged-in user to edit a selected note
 - `POST api/notebooks/:id/notes`=> This will allow the logged-in user to create a note in a specific notebook



WORK_IN_PROGRESS ROUTES
### ## Notes
 - `DELETE api/notebooks/:id/notes/:id`=> This will allow the logged-in user to move a note from a specific notebook to trash *Will implement trash feature if time permits!*

### ## Notebooks
 - `GET api/notebooks`=> This will return a JSON object with all the notebooks belonging to the logged-in user
 - `PATCH api/notebooks/:id`=> This allows the logged-in user to edit the name of a notebook
 - `POST api/notebooks`=> This will allow the logged-in user to create a notebook
 - `DELETE api/notebooks/:id`=> This will allow the logged-in user to move a notebook along with all its notes to trash *Will implement trash feature if time permits!

### ## Tags
 - `POST api/tags` This allows us to create a tag on a note.
 - `DELETE api/tags/:id` This allows us to delete an existing tag on note.


***
![Jean-Luc Picard - "Make it so"](https://cdn.drawception.com/images/panels/2017/11-18/9SkGhPwdGw-8.png)
