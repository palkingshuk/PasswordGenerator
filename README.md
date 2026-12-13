# Password Generator

A web page that creates random passwords. Built with plain HTML, CSS and JavaScript.

## Features

- Password length from 1 to 20, set with a slider (default 10)
- Choose uppercase letters, lowercase letters, numbers and symbols
- At least one character from every type you select
- Strength light: green, yellow or red, based on the length and the types used
- Copy button

## How to run

```bash
git clone https://github.com/palkingshuk/PasswordGenerator.git
```

Open `Password Generator/index.html` in a browser. Tick at least one box, then click "Generate password". With no box ticked, the button does nothing.

## Known limitations

- It uses `Math.random()`, which is not secure enough for real passwords. Treat this as a practice project.
- The digit 9 and the letters z and Z never appear, because the random range stops one short.
- The strength light remembers types you have since unticked, so it can show a password as stronger than it is. Reload the page to reset it.
- If the length is set lower than the number of ticked boxes, the password is longer than the slider shows.
- The copy icon path uses `images/` but the folder is named `Images/`, so the icon is missing on case-sensitive servers such as GitHub Pages. The favicon path is also wrong.
