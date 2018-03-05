# HTML
```
RESOURCE     ACTION                  ROUTE       METHOD

N/A          static_pages#root       /           GET
```


# API Endpoints
```
RESOURCE    ACTION       METHOD      ROUTE

users       #create      POST        /api/users
users       #show        GET         /api/users/:id
users       #update      PATCH       /api/users/:id
users       #destroy     DELETE      /api/users/:id
users       #follow      POST        /api/users/:userId/follow
users       #unfollow    DELETE      /api/users/:userId/follow

session     #create      POST        /api/session
session     #destroy     DELETE      /api/session

articles    #create      POST        /api/articles
articles    #index       GET         /api/articles
articles    #show        GET         /api/articles/:id
articles    #update      PATCH       /api/articles/:id
articles    #destroy     DELETE      /api/articles/:id
articles    #howl        POST        /api/articles/:articleId/howl
articles    #unhowl      DELETE      /api/articles/:articleId/howl

comments    #index       GET         /api/articles/:articleId/comments/
comments    #create      POST        /api/comments/
comments    #update      PATCH       /api/comments/:id
comments    #destroy     DELETE      /api/comments/:id
comments    #howl        POST        /api/comments/:commentId/howl
comments    #unhowl      DELETE      /api/comments/:commentId/howl

```



# Front-end Routes

```
ROUTE                         NAME / DESCRIPTION
/                             homepage, main article feed
/users/:userId                user show page, author article feed
/profile                      profile, article feed for current user
/articles/:articleId          article show page, includes comment feed
/articles/:articleId/edit     user-restricted article edit page
/articles/new                 creates new article and redirects to article's edit page
/settings                     user control panel
/manage-content               control panel for current user's articles and comments
```