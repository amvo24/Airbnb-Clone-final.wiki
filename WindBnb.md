Welcome to the WindBnb wiki!

# Database Schema
![diagram finalized](https://user-images.githubusercontent.com/98999277/180518189-547c34fa-19ce-4ae0-96c7-3510157bbf87.JPG)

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
