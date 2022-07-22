Welcome to the WindBnb wiki!

# Database Schema
![dbDiagram](https://user-images.githubusercontent.com/98999277/180579716-8b5d28dd-2a33-4ce4-8715-f6fd78d7b7ca.png)

# Redux State Shape
```js
store = {
    session: {},
    spots: {
        spotId: {
            spotData,
            reviews:{
                reviewId: {
                        reviewData,
                        user: {userData for who reviewed}
                    }
            },
            images: {normalizedImageData}
        },
        optionalOrderedList: []
    }
    bookings: {
        bookingId: {
            bookingData,
            user: {userData of user that booked}.
            spot: {spotData for the booking}
        },
        optionalOrderedList: []
    }
}
```

# Notes
* When querying spot, include reviews, include images
* When the user logs in, hydrate bookings slice of state for that user
* An efficient way to add a review for example, would be to create the review in the database, json the created review to redux, and then just add that one review to the store by spreading the old state at the upper level and the nested levels, and then adding the the new review in the normalized data

# Features List
* Spots
* Reviews
* Users
* Bookings

