# Coffee Rating Application

## Project Description
The Coffee Rating Application is a web-based voting system developed using Python, Flask, and SQLite.

Users can vote for their favourite coffee. The application stores votes in an SQLite database and displays coffee items according to their vote count.

## Features
- Displays five coffee varieties.
- Allows users to vote for their favourite coffee.
- Stores votes in an SQLite database.
- Automatically updates vote counts.
- Sorts coffees based on votes.
- Highlights the leading coffee.
- Returns a 404 error for an invalid coffee ID.

## Technologies Used
- Python
- Flask
- SQLite
- HTML
- CSS
- JavaScript

## Database Structure

Table Name: items

| Column | Description |
|---|---|
| id | Unique coffee ID |
| name | Coffee name |
| votes | Number of votes |

## Coffee Items
1. Cappuccino
2. Espresso
3. Latte
4. Mocha
5. Americano

## API Endpoints
- GET /items - Displays all coffee items and vote counts.
- POST /items/<id>/vote - Increases the vote count for a coffee item.

## How to Run the Project

1. Install Python.
2. Install Flask:

   pip install -r requirements.txt

3. Run the application:

   python -m flask --app app run

4. Open http://127.0.0.1:5000 in your browser.

## Developer
Internship Project - Coffee Rating Application
