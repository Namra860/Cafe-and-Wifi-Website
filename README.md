# Cafe & Wi-Fi Website

A Flask web application for finding cafes and checking their facilities, such as Wi-Fi, power sockets and toilets. Users can browse cafes, search by location, and add, update or delete cafe records.

## Features

- View a list of cafes with their details and facilities
- Search cafes by location
- Add a new cafe using a form
- Update an existing cafe's details
- Delete a cafe record
- Data stored in an SQLite database

## Tech Stack

- **Backend:** Python, Flask
- **Database:** SQLite
- **Forms:** Flask-WTF / WTForms
- **Frontend:** HTML, CSS, Jinja2 templates

## Project Structure


├── main.py             # Flask app, routes and database logic
├── forms.py            # Form classes
├── templates/          # HTML templates (index, cafes, add, update, search)
├── static/             # CSS and static files

## What I Learned

- Building routes and handling GET and POST requests in Flask
- Using Jinja2 templates to display data dynamically
- Performing CRUD operations with SQLite
- Creating and validating forms

## Future Improvements

- User login and authentication
- Pagination and filters (Wi-Fi, sockets, price)
- Cafe images and ratings
- Deployment to a hosting platform



