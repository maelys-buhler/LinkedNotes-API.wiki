Welcome to the LinkedNotes-API wiki!  

List of routes:

Routes marked with /* must contains api key in X-API-KEY in header of request

- /links/
    - \* GET / : get all links between notes accessibles to the user
    - \* GET /{id} : get link if accessible to the user
    - \* POST / : create new link
    - \* PUT / : edit link if one of the note is owned by the user
    - \* DELETE /{id} : delete link if one of note is owned by the user

 - /notes/
    - \* GET / : get all notes accessible to the user
    - \* GET /{id} : get note if accessible to the user
    - \* POST / : create new note
    - \* PUT / : edit note if owned by the user
    - \* DELETE /{id} : delete note if owned by user

- /tags/
    - \* GET / : get all tags
    - \* GET /{id} : get tag
    - \* POST / : add new tag

- /types/
    - \* GET / : get all types
    - \* GET /{id} : get type
    - \* POST / : add new type

- /users/
    - POST / : add new user and get api_key