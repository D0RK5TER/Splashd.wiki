# Splashd Redux Store Shape:
```
store = {
  session: {},
  drinkReviews: {
    [reviewId]: {
        reviewData,
        User: {
          userData,
        },
    }
  },
  allDrinks: {
    [drinkId]: {
       ...drinkData,
    }
  }
  singleDrink: {
    ...drinkData,
  },
  singleBrewery: {
    ...breweryData,
  },
  allBadges: {
    drinkId: [
       ...allBadgesData,
    ]
  },
  sessionBadges: {
     sessionId: [
     ...userAchievedBadgesId
     ],
  }
}
```