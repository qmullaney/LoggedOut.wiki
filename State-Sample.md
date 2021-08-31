``` js
{   
 ui: {   
    loadingMainPage: false,   
    PostFormModal: false,
    profileModal: false   
 },    
 errors: {    
    sessionErrors: ["Wrong credentials"],     
    newUserError: ["Password too short"],   
    postCreationError: ["Posts must have body content]"   
 },   
 entity: {   
    users: {   
      1 : {   
        id: 1,  
        name: "Quinn the Eskimo",   
        work: "eskimoing",   
        about: "an eskimo"  
      }    
    },   
    posts: {   
      2: {  
        id: 2,  
        title: "about being an eskimo",  
        body: "very fun",
        author_id: 1  
      }   
    },
    comments: {
      1: {
        id: 1,
        body: "wow I agree....with myself? I guess that makes sense",
        author_id: 1,
        post_id: 2
      }
    }
  },
  postLikes: {
    1: {
      id: 1,
      liker_id: 1,
      likeable_id: 2
     }
  },
  commentLikes: {
    2: {
      id: 3,
      liker_id: 1,
      likeable_id: 1
    }
  },
  connections: {
    1: {
      id: 1,
      connector_id: 1,
      connectee_id: 2
    }
  }  
}
