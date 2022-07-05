          <Route exact path="/"
            <AllDigsPage/>
          </Route>
          <Route exact path="/signup">
            <SignupFormPage />
          </Route>
          <Route exact path="/digs">
            <UsersDigs />
          </Route>
          <Route exact path="/digs/new">
            <NewDigForm />
          </Route>
          <Route exact path="/digs/:digId">
            <Dig/>
          </Route>
          <Route exact path="/digs/:digId/edit">
            <EditDigForm />
          </Route>
          <Route exact path="/digs/:digId/bookings">
            <HostsBookings />
          </Route>
          <Route exact path="/bookings">
            <UsersBookings/>
          </Route>
          <Route exact path="/bookings/:bookingId">
            <Booking/>
          </Route>
          <Route exact path="/reviews">
            <UsersReviews/>
          </Route>
          <Route exact path="/about-me">