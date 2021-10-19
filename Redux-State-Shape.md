state: {

    **sessionUser**: { id: 1, name: 'name', email: 'email', bio: 'bio', is_superhost: false },
    
    **locations**: ['New York', 'Virginia', 'Texas'],
    
    **spots**: { 1: {name: '', price: 100, total_guests: 3, num_bedrooms: 2, num_beds: 2, num_baths: 3, type: 'condo' ?avgRating?: 4.6}},
    
    **currentSpot**: {name: '', price: 100, description:'', city: '', st_address: '', lng: 'longitude', lat: 'latitude' total_guests: 3, 
    num_bedrooms: 2, num_beds: 2, num_baths: 3, type: 'condo' avgClean: 4.6, avgAcc: 4, avgComm: 5, avgLoc: 4.5, avgCI: 5, avgVal: 3.5, 
    host: {name: '', bio: '', joinDate: 'createdAt' }, spotPics: ['url', 'url', 'url'] },
    
    **reviews**: { 1: {user: {name: ''}, review_text: '', date: 'createdAt' }},
   
    **bookings**: { 1: {spotName: '', spotCity: '', spotPic: 'url', spotHost: {userId: 1, name: ''}, spotCheckIn: '', spotCheckOut: '', 
    numGuests: 3, spotPrice: 100}},

    **currProfile**: { 1: {name: '', joinDate: 'createdAt', bio: '', profilePic: 'url', userId: 1}}

    

}