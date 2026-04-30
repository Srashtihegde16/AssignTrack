# AssignTrack

## Assignment Workflow & Submission Tracking System

---

## Overview

AssignTrack is a backend system that manages assignments and tracks student submissions. It provides APIs for creating assignments, submitting work, and enforcing deadlines.

---

## Problem

Manual assignment handling (emails/spreadsheets) makes it difficult to track submissions and enforce deadlines.

---

## Solution

This project provides a REST API to:

* Create assignments
* Submit student responses
* Enforce deadlines
* Track submissions

---

## Tech Stack

* Node.js
* Express.js
* MongoDB
* Mongoose
* Postman

---

## Features

* Create and retrieve assignments
* Submit assignments
* Deadline validation (no late submissions)
* Assignment status handling (active / closed)
* View submissions per assignment
* Logging middleware

---

## API Endpoints

### Assignments

* POST /assignments
* GET /assignments
* GET /assignments/:id

### Submissions

* POST /submissions
* GET /submissions/:assignmentId

---

## How It Works

1. Create an assignment with a due date
2. Store it in MongoDB
3. Submit using assignmentId
4. System checks deadline and status
5. Accepts or rejects submission

---

## Database

MongoDB is used to store:

* Assignments
* Submissions

---

## Middleware

Logs each request:
POST /assignments
GET /assignments
POST /submissions

---

## Testing

APIs tested using Postman.

---

## Conclusion

AssignTrack improves assignment handling by enforcing deadlines and maintaining structured records.

---

## Author

Developed as part of an academic project.
