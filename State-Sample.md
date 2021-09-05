``` js
{   
 ui: {   
    loadingMainPage: false,   
    postFormModal: false,
    profileModal: false   
 },    
 session: {
    id: null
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
        authorId: 1  
      }   
    },
    comments: {
      1: {
        id: 1,
        body: "wow I agree....with myself? I guess that makes sense",
        authorId: 1,
        postId: 2
      }
    },
    postLikes: {
      1: {
        id: 1,
        likerId: 1,
        likeableId: 2
       }
    },
    commentLikes: {
      2: {
        id: 3,
        likerId: 1,
        likeableId: 1
      }
    },
    connections: {
      1: {
        id: 1,
        connectorId: 1,
        connecteeId: 2
      }
    }
  }  
}
