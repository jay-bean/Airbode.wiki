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
          dig: {digData for the booking}
      },
      optionalOrderedList: []
  }
}
```