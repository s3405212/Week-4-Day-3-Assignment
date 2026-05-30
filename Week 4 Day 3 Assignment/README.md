# m3-simplekitchen-app

Module 3 Week 4 Day 3 Lab Assignment.

This project integrates the provided `registration-form` Express/MongoDB app with the `simplekitchen` page from the Week 3 Day 3 homework.

## Included requirements

- MongoDB database name changed to `simplekitchen`
- Express app preserved from the registration-form starter
- Simple Kitchen `index.html` converted into `views/index.pug`
- Registration form integrated into the Simple Kitchen app
- Thank-you page added
- Simple Kitchen CSS, SCSS, and images moved into `public`
- Original form CSS renamed to `form.css`

## Run the app

Install packages:

```bash
npm install
```

Start MongoDB on Mac:

```bash
brew services run mongodb-community
```

Start SASS watch:

```bash
npm run sass
```

Start Express with nodemon:

```bash
npm run watch
```

Open:

```text
http://localhost:3000
```

Routes:

- `/` Simple Kitchen home page
- `/form` registration form
- `/thank-you` thank-you page
- `/registrations` protected registration listing
