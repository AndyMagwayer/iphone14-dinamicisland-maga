# iphone14-dinamicisland-maga

Browser prototype. Source: [index.html](index.html), [main.css](main.css), [main.js](main.js).

## Locale and leading-zero checks for the clock

[`main.js`](main.js) uses the browser’s local `Date` and hard-coded Turkish weekday and month arrays. Its zero-padding branches do not cover both hour and minute independently. For a reusable clock, test a time such as 08:05 and an afternoon time such as 14:05 separately, and choose the displayed locale explicitly.
