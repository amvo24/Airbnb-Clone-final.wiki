Welcome to the WindBnb wiki!

# Database Schema
![dbDiagram](https://user-images.githubusercontent.com/98999277/180518532-0d83ecb7-e894-4a8d-8465-788ba39adc1e.png)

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
