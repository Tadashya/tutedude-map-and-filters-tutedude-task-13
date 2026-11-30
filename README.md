# Student Records

A responsive student-records webpage built with HTML, CSS, and vanilla JavaScript.

## Included files
- `index.html` — complete webpage, styling, sample student data, dynamic card rendering, and live name search.

## Features
- Student objects contain `name`, `marks`, `class`, and `address`.
- Student cards are generated dynamically with JavaScript `map()`.
- The search field filters names in real time with JavaScript `filter()`.
- Search is case-insensitive and displays a helpful message when there are no matches.
- Responsive layout for desktop, tablet, and mobile screens.

## Run the project
1. Extract the ZIP file.
2. Open the `StudentRecords` folder.
3. Double-click `index.html` or open it in a web browser.

No server, package installation, or external library is required.

## Customise the records
Open `index.html` and edit the `students` array in the `<script>` section. Each student should use this structure:

```js
{ name: "Student Name", marks: 85, class: "10-A", address: "City, State" }
```

The included student entries are sample demonstration data.
