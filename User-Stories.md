# Reviews 
## Create Reviews
- As a _logged in user_, I wanted to be able to post new reviews.
- When I'm on the /api/drinks/:drinksId/review
   I can write and submit a new Review

## Read a Review
- As a _logged in or logged out user_, I want to be able to view the reviews of drinks. 
- When I'm on /api/drinks/reviews/:reviewsId
 I can view the content of a specific review of a drink

## Update a Review
- As a _logged in user_, I want to be able to update my review of drinks.
- When I'm on /api/reviews/:reviewsId
   I can click "Edit" to make changes to a review I already posted

## Delete a Review
- As a _logged in user_, I want to be able to delete my review of drinks. 
- When I'm on /api/reviews
I can click "Delete" to discard a review I previously made. 

# Badges
## Create a Badge
- As an _owner of a spot_, I want to be able to create a badge for our spot, if a user leaves a review.
- When I'm on /api/brewery/:breweryid/badge
I can create a badge for our brewery

## Read a Badge
- As a _logged in user_, I want to be able to view all the badges I received from leaving reviews at breweries. 
- When I'm on /api/user/badges
I can view the selection of badges I have accrued. 
