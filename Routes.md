# `/home`
* `GET /home`
* `POST /home`

Will show the home/splash page(before user login/signup)
***

# `/login`
* `GET /login`
* `POST /login`

Will show the login page.
***
# `/signup`
* `GET /signup`
* `POST /signup`

Will show the signup page. redirects to the `/profile/id` page 
***
# `/game/:id`
* ` GET /game/:id`
* ` POST /game/:id`

These routes will show the user the game and reviews based on the game the user clicks on, based on id.

***
# `/profile/:id`


* /profile/id
* /profile/id/bookshelves
* /profile/id/bookshelves/want_play
* /profile/id/bookshelves/have_played
* /profile/id/bookshelves/currently_playing

* /genre
* /genre/genreid

* /systems
* /systems/systemid

