# Assignment 1 – Python Programming

Assignment 1 – Python programming

## 1. API data retrieval and storage: books

Repository used: EduBook API

https://github.com/RishiAnand108/Edubook-Api

The EduBook API is a FastAPI application that demonstrates fetching book data from the Open Library search API and persisting it in a local SQLite database. Its README documents a GET endpoint at /books/fetch, which requests a small set of Python-related books, extracts fields such as title, author and publication year, inserts the records into the books table, and returns the inserted records.

The database table is documented as books(id, title, author, publication_year). The project separates route/application code from service logic, with services/books.py handling book-related functionality and database.py responsible for database setup.

Design considerations: check the HTTP response status, apply a request timeout, handle connection and JSON-decoding errors, validate missing fields, use parameterized SQL, and close database resources safely. The current README notes that each fetch inserts new rows, so repeated calls can create duplicates. A production improvement would be to define a stable unique key (for example, an Open Library work identifier) and use an upsert or duplicate check.

Accuracy note: this repository demonstrates the requested API-to-SQLite book workflow. Confirm the exact field-mapping and error-handling implementation in services/books.py before describing those details as implemented.

## 2. Student test scores: average and bar chart

The EduBook API also contains a /students/analysis endpoint. According to its README, it currently uses in-code sample student records, calculates the average score, creates a Matplotlib bar chart saved as students_chart.png, and returns the student records, average and chart path.

The assignment asks for student data to be fetched from an API. Therefore, the existing endpoint is a partial match rather than a complete implementation of that requirement. To make it fully compliant, retrieve the student JSON from a documented external endpoint, check the HTTP status and response schema, validate that each score is numeric and within the expected range, then calculate the mean and plot each student's score. Handle missing or invalid scores explicitly rather than silently treating them as zero.

A bar chart is appropriate because the students are discrete categories and the chart compares one score per student. A horizontal average reference line can help compare individual results with the group mean. For a large dataset, consider pagination or aggregation rather than loading every record into memory.

Repository: https://github.com/RishiAnand108/Edubook-Api

## 3. CSV import into SQLite

The EduBook API documents a POST /users/upload endpoint that accepts a CSV file as multipart/form-data. It reads name and email values and inserts non-empty rows into the users table. The documented table is users(id, name, email).

A robust implementation should use csv.DictReader (or an equivalent CSV parser), validate required columns, normalize email addresses, validate email syntax, and use parameterized SQL statements. The email column should have a UNIQUE constraint if duplicate accounts are not allowed. Use a transaction so the import can be rolled back if a database error occurs, and return a useful summary of inserted, skipped and rejected rows.

The current README explicitly describes CSV validation as minimal: it checks the file extension and non-empty name/email fields. It does not claim comprehensive email validation or duplicate protection. Those should be treated as improvements unless confirmed in the source code.

Repository: https://github.com/RishiAnand108/Edubook-Api

## 4. Link to the most complex Python code

Primary candidate to verify: AirAware – a Python/FastAPI environmental forecasting application with forecast endpoints and an AI question-answering component.

AirAware GitHub repository

Why this is a useful code sample: it can demonstrate API route design, request/response handling, model-serving integration, data processing and separation of backend responsibilities. Before submitting, identify the exact Python modules that contain the most substantial logic and confirm that the repository is public and up to date.

Alternative: EduBook API is the directly verifiable assignment-specific example, but it is a smaller demonstration project rather than necessarily the candidate's most complex Python code.

## 5. Link to the most complex database code

Recommended project to evaluate: CardioRhythm-AI / CardioEdge, described by the candidate as using FastAPI, PostgreSQL, MLflow and Docker. Use this only if the repository contains substantial database models, relationships, migrations or repository/service-layer code.

GitHub - RishiAnand108/CardioRhythm-AI · GitHub.

Database code to point the reviewer toward: model definitions, database/session configuration, CRUD or repository functions, migrations, and any non-trivial queries. Do not share confidential employer or internship code.
