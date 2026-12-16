# iphone14-dinamicisland-maga

Browser prototype. Source: [index.html](index.html), [main.css](main.css), [main.js](main.js).

## The wallpaper is a CSS override stack

The `.iphone-14` rule in [`main.css`](main.css) declares several `background-image` values in succession. The last valid declaration wins; these are not a rotating wallpaper set or network-failure fallbacks. Edit the effective declaration when swapping the wallpaper, then check the screen with the image request blocked to see the background color.
