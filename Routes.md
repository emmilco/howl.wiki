# HTML
```
RESOURCE     ACTION                  ROUTE       METHOD

N/A          static_pages#root       /           GET
```


# API Endpoints
```
RESOURCE    ACTION       ROUTE               METHOD

users       #create      /api/users          POST
users       #show        /api/users/:id      GET
users       #update      /api/users/:id      PATCH
users       #destroy     /api/users/:id      DELETE

session     #create      /api/session        POST
session     #destroy     /api/session        DELETE

articles    #create      /api/articles       POST
articles    #index       /api/articles       GET
articles    #show        /api/articles/:id   GET
articles    #update      /api/articles/:id   PATCH
articles    #destroy     /api/articles/:id   DELETE

comments    #create      /api/comments/      POST
comments    #update      /api/comments/:id   PATCH
comments    #destroy     /api/comments/:id   DELETE

howls       #create      /api/howls/         POST
howls       #destroy     /api/howls/:id      DELETE

follows     #create      /api/follows/       POST
follows     #destroy     /api/follows/:id    DELETE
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