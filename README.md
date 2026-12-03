# JavaScript Alert and Page Redirect on Load
JavaScript Essentials 

## Overview

This is a JavaScript mini-project that prompts the user with an alert message when the web page loads, and then automatically redirects them to a new page. The JavaScript logic is embedded directly within the `index.html` file using `<script>` tags, creating a single, self-contained web page. 

When the page loads, it asks the user if they want to visit the "Web Application Designer" and routes them to the `home.html` page located in the `challenge3` directory.

## Objective

The aim of this project is to create a JavaScript program that executes upon page load to:
1. Display a confirmation/alert message to the user.
2. Redirect the user's browser to a different HTML file (`../challenge3/home.html`) immediately after the alert is acknowledged.

## Instructions Completed

- Created a new project folder and saved the HTML file.
- Embedded JavaScript code directly within the HTML document using `<script>` tags.
- Used the `window.onload` event to ensure the script runs only after the page has fully loaded.
- Used the `alert()` function to display a prompt message.
- Used `window.location.href` to redirect the browser to a new URL.
- Opened the HTML file in a web browser to test the functionality.

## Technologies Used

- **HTML5:** For structuring the web page and embedding the script.
- **JavaScript:** For client-side logic, event handling, and browser API manipulation.

## Project Structure

java_challenge/
│
├── index.html          # The main HTML file containing both the page structure and embedded JavaScript
└── styles.css
└── README.md

│
../challenge3/          # The target directory for the redirect
└── home.html           # The destination page the user is redirected to
```

## How It Works

The JavaScript code is placed directly inside `<script>` tags within the `index.html` file. 

1. **`window.onload`**: This event listener waits until the entire page has fully loaded before executing the code inside it.
2. **`alert()`**: This triggers a browser pop-up with the message: *"Do you want to visit the Web Application Designer?"*. The script pauses until the user clicks "OK".
3. **`window.location.href`**: Once the user dismisses the alert, this property changes the current URL of the browser window, effectively redirecting the user to `../challenge3/home.html`.

### Embedded JavaScript Code

```html
<script>
    window.onload = function() {
        alert("Do you want to visit the Web Application Designer?");
        window.location.href = "../challenge3/home.html";
    };
</script>
```

## How to Run the Project

1. Download or clone this repository.
2. Ensure the folder structure is maintained (the `challenge3` folder with `home.html` must exist in the parent directory).
3. Double-click the `index.html` file to open it in your web browser.
4. An alert message will appear automatically when the page loads.
5. Click **"OK"** on the alert, and you will be automatically redirected to the Web Application Designer home page.

## Key Skills Demonstrated

- **Event Handling:** Using the `window.onload` event to control script execution timing.
- **Browser API Manipulation:** Using the `window.location` object to control browser navigation and URL routing.
- **User Interaction:** Utilizing the native `alert()` dialog box.
- **Embedded Scripting:** Writing and executing JavaScript directly within an HTML document for self-contained web pages.
- **Relative Pathing:** Navigating directory structures using relative paths (`../`) for redirects.


## Author

Created by: Zimran Paul  
**Date:** 3rd December 2026
