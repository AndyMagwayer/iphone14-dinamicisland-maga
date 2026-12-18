# iphone14-dinamicisland-maga

Browser prototype. Source: [index.html](index.html), [main.css](main.css), [main.js](main.js).

## Why the date can render while widgets fail

[index.html](index.html) loads `main.js` in the document head without `defer`. The script schedules the date and clock updates, then immediately looks up the bell and binds its click handler. If the console reports a null control, check script timing before editing widget CSS; initialize widgets only after their markup is available.
