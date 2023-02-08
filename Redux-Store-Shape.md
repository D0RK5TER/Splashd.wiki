# Splashd Redux Store Shape:
```js
store = {
  session: {},
  drinks: { byId: {}, allDrinks: [...list of drink obj]},
  reviewOfDrinks: { byId: {}, allReviews: [...list of review for drinks]},
  brewery: { byId: {} },
  badges: { byId: {}, allBadges: [...list of all badges]},
}
```