```
store = {
  session: {},
  digs: {
      digId: {
          digData,
          images: {normalizedImageData}
      },
      optionalOrderedList: []
  },
  reviews:{
    reviewId: {
            reviewData,
            user: {userData for who reviewed}
        }
  },
  bookings: {
      bookingId: {
          bookingData,
          user: {userData of user that booked},
          spot: {spotData for the booking}
      },
      optionalOrderedList: []
  }
}
```