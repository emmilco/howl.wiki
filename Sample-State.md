```

{
  ents: {
    users: {
      244: {
        id: 244,
        full_name: "Bob Robertson",
        bio: "An honest man.",
        avatar_url: "http://www.unsplash.com/fakeimage.png",
        creation_date: "2018-02-27 10:23:54"
        },
        
      417: {
        id: 417,
        full_name: "Sarah Gwondon",
        bio: "Flying high upon the seaward slopes of Surrey.",
        avatar_url: "http://www.unsplash.com/fakeimage.png",
        creation_date: "2018-02-27 10:23:54"
        },

      // NOTE: "articles" have been fetched for the user below, indicating
      // that his profile page has been visited.  Note also that his email address
      // has been fetched, indicating that he is the currentUser, and
      // he has visited the settings page.

      379: {
        id: 379,
        full_name: "Rex Farley",
        bio: "A stern mastiff, staring outward into the dawn.",
        e-mail: "rex.farley@fakedomain.com",
        avatar_url: "http://www.unsplash.com/fakeimage.png",
        creation_date: "2018-02-27 10:23:54",
        articles: [ 114, 34, 1442 ],
        followees: [ 379, 417, 244 ]
        }
      },
      
    articles: {
      1934: {
        id: 1934,
        title: "Why gondolas are on the wane in America",
        author_id: 379,
        featured_image_url: "http://www.unsplash.com/fakeimage.png",
        publish_date: "2018-02-27 10:23:54",
        chunks: [ 66402, 22989, 50837, 37930, 15286 ],
        current_user_likes: false
        },
        
      2343: {
        id: 2343,
        title: "How nouns became verbs",
        author_id: 379,
        featured_image_url: "http://www.unsplash.com/fakeimage.png",
        publish_date: "2018-02-27 10:23:54",
        chunks: [ 85402, 2989, 35087, 7370, 51586 ],
        current_user_likes: false
        },

      5464: {
        id: 5464,
        title: "American Apocalypse: The Decline of US Steel",
        author_id: 379,
        featured_image_url: "http://www.unsplash.com/fakeimage.png",
        publish_date: "2018-02-27 10:23:54",
        chunks: [ 2854, 4289, 5087, 3720, 5586, 632, 2968 ]
        current_user_likes: false
        }
      },

    chunks: {
      4131: {
        id: 4131,
        text: "I saw the best minds of my generation destroyed by madness, starving, hysterical, naked, wandering through the streets at dawn searching for an angry fix",
        chunkable_id: 31949,
        content_type: "paragraph"
        ord: 1
        },
        
      3242: {
        id: 3242,
        url: "http://www.unsplash.com/fakeimage.png",
        chunkable_id: 2343,
        content_type: "image"
        ord: 2
        },

      4565: {
        id: 4565,
        chunkable_id: 2343,
        content_type: "divider"
        ord: 5
        }
      },

    comments: {
      31949: {
        id: 31949,
        author_id: 379,
        article_id: 1934,
        publish_date: "2018-02-27 10:23:54",
        chunks: [ 4142, 2132 ]
        current_user_likes: false
        },
        
      42333: {
        id: 42333,
        author_id: 379,
        parent_id: 31949,
        article_id: 1934,
        publish_date: "2018-02-27 10:23:54",
        chunks: [ 6142, 2172 ]
        current_user_likes: false
        },

      65444: {
        id: 65444,
        author_id: 379,
        article_id: 1934,
        publish_date: "2018-02-27 10:23:54",
        chunks: [ 7232 ]
        current_user_likes: false
        }
      }
    },

  ui: {},
  errors: {},
  session: {
    currentUser: {
      id: 379
      }
    }
}


```