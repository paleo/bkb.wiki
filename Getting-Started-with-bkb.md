# Install

```bash
npm install bkb webpack
```

# Create the application

We need a small HTML file:

```html
<!-- dist/app.html -->
<!DOCTYPE html>
<html>
<head>
  <meta charset="UTF-8">
  <title>Bkb App</title>
  <link rel="stylesheet" href="smallteam.css">
  <script src="bundle.js" defer></script>
</head>
<body>
  <div class="js-app"></div>
</body>
</html>
```

Then, we can create our first application:

```typescript
// src/App/App.ts
import { ApplicationDash } from "bkb"

export default class App {
  constructor(private dash: ApplicationDash<App>, el: HTMLElement) {
    el.innerHTML = `<p>Hello, World!</p>`
  }
}
```

```typescript
// src/index.ts
import { createApplication } from "bkb"
import App from "./App/App"

function startup() {
  let el = document.querySelector(".js-app")
  if (el)
    createApplication(App, el)
}

document.addEventListener("DOMContentLoaded", startup)
```

We need a configuration for Webpack that uses `ts-loader`.

Then, these two files have to be build:

```bash
webpack
```