# Redux Store Tree

````Javascript
const state = {
  session: {
    user: {
      id: 1,
      firstName: "John",
      lastName: "Smith",
      email: "johnsmith@demo.com",
      username: "JohnSmith",
      createdAt: "2023-06-25T18:03:54.000Z",
      updatedAt: "2023-06-25T18:03:54.000Z",
    },
  }

  spots: {
   allSpots: {
      1: {
        id: 1,
        ownerId: 2,
        address: "Gotham City",
        city: "New York",
        state: "NY",
        country: "United States of America",
        lat: 40.7128,
        lng: -74.006,
        name: "The Batcave",
        description: "The hidden lair of the Dark Knight",
        price: 500,
        createdAt: "2023-06-25T18:03:54.000Z",
        updatedAt: "2023-06-25T18:03:54.000Z",
        avgRating: 1,
        previewImage: "demoimg.jpg",
    },
    currentSpot: {
        id:2,
        ownerId:4,
        address:"890 5th Ave",
        city:"New York",
        state:"NY",
        country:"United States of America",
        lat:40.7677,
        lng:-73.9693,
        name:"Avengers Tower",
        description:"The headquarters of the Earth's mightiest heroes",
        price:2500,
        createdAt: "2023-06-25T18:03:54.000Z",
        updatedAt: "2023-06-25T18:03:54.000Z",
        numReviews:2,
        avgRating:4,
    },
    userSpots: {
      1: {
        id: 1,
        ownerId: 2,
        address: "Gotham City",
        city: "New York",
        state: "NY",
        country: "United States of America",
        lat: 40.7128,
        lng: -74.006,
        name: "The Batcave",
        description: "The hidden lair of the Dark Knight",
        price: 500,
        createdAt: "2023-06-25T18:03:54.000Z",
        updatedAt: "2023-06-25T18:03:54.000Z",
        avgRating: 1,
        previewImage: "demoimg.jpg",
    }
  },
  reviews: {
    8: {
      id:8,
      spotId:4,
      userId:5,
      review:"An incredible experience. The Sanctum Sanctorum is a mystical abode like no other.",
      stars:5,
      createdAt:"2023-07-16T04:00:42.000Z",
      updatedAt:"2023-07-16T04:00:42.000Z",

    }
  },
  images: {
    previewImage: {
       id:1,
       url:"https://s.yimg.com/uu/api/res/1.2/Y.jpg",
       preview: true,
    },
    images: {
     1: {
       id:1,
       url:"https://media.architecturaldigest.com/photos/6228fa1eb39072781eaf9e39/master/w_1280,c_limit/FBT1XK.jpg",
       preview:false
     }
  }
};
````

