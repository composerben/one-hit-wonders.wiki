# User-facing routes

# ```/```
### Splash page
This page displays a summary of the site, encouraging users to click links and browse

# ```/login```
### Log in page
This page displays a log in form.
* ```GET /login```
* ```POST /login```

# ```/signup```
### Sign up page
This page displays a signup form.
* ```GET /signup```
* ```POST /signup```

# ```/users/:id```
### User profile page
This page displays a users kits and their "favorites" collection.
  * A logged in user is directed to their profile page.
* ```GET /users/:id```
* ```POST /users/:id/kits```
* ```POST /users/:id/favorites```

# ```/users/:id/kits/:id```
### Individual kit pages
This page displays the samples associated with a given kit, as well as user reviews of the kit

* ```GET /users/:id/kits/:id```
* ```GET /kits/:id/reviews```
* ```POST /kits/:id/reviews```
* ```PUT /users/:id/kits/:id```
* ```DELETE /users/:id/kits/:id```

# ```/kits```
### Kits list
This page lists all the kits from all the users on the site
  * This can therefore redirect you to individual kit pages

* ```GET /kits```

# ```/kits/new```
### New kit form
This page renders a form where a logged-in user can create a new kit

* ```GET /kits/new```
* ```POST /users/:id/kits```

# ```/hit-stuff```
### Drum kit player
This page renders a visualized computer keyboard where you can play samples triggered by keystroke. 
There will be a menu on the left side of the page with dropdowns for each drum type.

* ```GET /hit-stuff```
