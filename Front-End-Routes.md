## Unauthorized User
- route = '/' - Splash Page
- route = '/spots/:location - All spots at filtered location
- route = '/spots/<int:id>' - Single specific spot page
- route = '/user/<int:id>' - Single specific users page

## Authorized User (all of the above routes)
- route = '/user/<int:id>/bookings' - All bookings for their account.
- route = '/bookings/<int:id>' - Single specific booking.