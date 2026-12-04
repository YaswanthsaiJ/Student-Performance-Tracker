# Student Performance Tracker

A single-page web app for recording student certificates and self-reported LeetCode progress. The Student Portal collects submissions, and the Staff Dashboard lets you browse and manage records saved in the current browser.

## Run locally

The app uses plain HTML, CSS, and JavaScript. With Git and Python 3 installed, run:

```sh
git clone https://github.com/YaswanthsaiJ/Student-Performance-Tracker.git
cd Student-Performance-Tracker
python -m http.server 8000 --bind 127.0.0.1
```

Open [http://127.0.0.1:8000/](http://127.0.0.1:8000/) in your browser. No packages or build step are required. The markup, styles, and scripts are all in [index.html](index.html).

## Student Portal

1. Open **Student Portal** and enter a name, roll number, department, LeetCode profile URL, and the number of problems solved. The LinkedIn profile URL is optional.
2. Choose at least one PDF or image certificate. You can select multiple files and preview them before submitting.
3. Select **Upload Data** to save the record. Submitting again with the same roll number updates the student details and appends the new certificates to the existing record.

Problem counts are entered manually.

## Staff Dashboard

Open **Staff Dashboard** and use the demo passcode defined in the `showStaffDashboard` function in [index.html](index.html).

- Search by student name, roll number, or department. The student, certificate, and problem totals reflect the current search results.
- Open a student card to see certificate previews and submission details.
- Use **Delete** on a student card to remove the record after confirming.

## Data storage

Records and certificate files are stored in the browser's `localStorage`. Use the same browser profile and local URL to view your submissions after reloading. Clearing site data removes the saved records.

The staff passcode is checked in client-side JavaScript. Use sample records and certificates when trying the app.
