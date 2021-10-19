# without Login
- route = '/' - splash page.
- route = '/login' methods=['GET', 'POST'] - logs user in.
- route = '/signup/' methods=['GET', 'POST'] - creates new users account and logs that user in.
- route = '/spots' - loads all spots available for booking.
- route = '/spots/:location' - loads all spots available for booking in a desired area.
- route = '/spots/<int:id>' - loads the SINGLE specific spot that the user wants to see.
- route = '/spots/<int:id>/reviews' - loads all the reviews for the specific spot that the user is viewing.

# with LOGGED IN USER
- route = '/spots' methods=['POST'] - allows logged in user to create a spot listing.
- route = '/spots/<int:id>' methods=['PATCH', 'DELETE'] - allows logged in user to update and delete their listings.
- route = '/reviews' methods=['POST'] - allows logged in users to create reviews.
- route = '/reviews/<int:id>' methods=['DELETE'] - allows logged in users to delete the reviews that they have created.
- route = '/profile/<int:id>' methods=['GET', 'PATCH'] - allows users to view their profile page and update profile information.
