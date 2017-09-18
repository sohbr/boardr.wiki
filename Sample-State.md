```
{      
  entities: {
    users: {
      id: 50,
      username: "username",
      password_digest: "digest string",
      email: "email string",
      created_on: "09/09/2009",
    },
    photos: {
      id: 1,
      title: "photo title",
      description: "description of photo",
      user_id: username,
      uploaded_on: "03/26/1986",
      image_url: "www.image.com/13fh32ilfj"
    },  
    albums: {  
      id: 2,
      title: "album title",
      description: "description of album",
      user_id: username,
      created_on: "08/08/2017"
    },  
    comments: {  
      id: 3,
      body: "text input blah blah",
      photo_id: 3,
      authored_by: username,
      created_on: "08/08/2017"
    },  
    tags: {
      id: 5,
      tag_name: "string",
      photo_id: [1, 2, 3, 5],
   
    }  
  },  
  session: {  
    currentUser: {
      id: 57,
      username: "blue_hawk",
      image_url: "https://cdn.pixabay.com/photo/2013/12/29/03/47/hawk-234999_960_720.jpg"
    } 
  },  
  errors: {  
    session: [],  
    tagging: [],  
    comments: [],  
    uploading: [],  
    album: []  
  },  
  ui: {  
    loading: true/false  
  }  
}  
```
