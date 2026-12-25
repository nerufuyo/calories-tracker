<img src=".github/banner.jpg" alt="Calories Tracker as a nutrition facts label: 0 g framework, 0 g bundler, 0 g server of its own" width="100%">

# Calories Tracker

**Goal - Food = Remaining.** That line is at the top of every day in the diary, and the rest of the app exists to fill it in.

Try it at [calories-tracker-a6aa0.web.app](https://calories-tracker-a6aa0.web.app).

<img src="caloriestracker.gif" alt="Calories Tracker walkthrough" width="100%">

- **Goal.** Calories per day, from a start date to an end date or with no end. The goal page links to the FDA's recommendation if you have no number in mind
- **Food.** Start typing a name and the USDA FoodData Central API suggests matches. Enter the serving size in grams and it works out the calories. Every item goes under breakfast, lunch, dinner or snack
- **Remaining.** Per day in the diary, or as a month calendar with the total and goal in each square. The summary splits any date range by meal

Accounts use email and password, with pages to edit your profile and change the password.

## Ingredients

Plain HTML, SCSS and JavaScript modules, with no framework, no bundler and no server of its own. `public/` holds the landing and login pages. `public/user/` is the app, a hash-routed single page with a presenter and a view per screen. Firebase does the logins and keeps three Firestore collections: `userProfile`, `foodDiaries` and `goals`.

## Preparation

With the [Firebase CLI](https://firebase.google.com/docs/cli):

```sh
firebase emulators:start --only hosting   # http://localhost:5000
npm install && npm run lint:scripts       # lint with autofix
```

To cook with your own backend, change the Firebase config in `public/assets/script/globals/config.js`, the project in `.firebaserc` and the USDA key in `public/user/assets/scripts/data/FoodAPI.js`. The Firestore rules are not in this repo.

## Made by

Team CSD-165, as the capstone project for Dicoding's Certified Independent Study program: Imam Firdaus Dwimeianto ([LinkedIn](https://www.linkedin.com/in/idwimeianto/)) and Listyo Adi Pamungkas ([LinkedIn](https://www.linkedin.com/in/listyo-adi-pamungkas-851490205/)). Icons from [Font Awesome](https://fontawesome.com/v5.15/icons), illustrations from [Freepik](https://www.freepik.com/).
