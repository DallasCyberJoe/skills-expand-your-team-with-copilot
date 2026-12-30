# Mergington High School Activities

A website for browsing extracurricular activities at Mergington High School. Teachers can register and unregister students.

## Features

- View activities, schedules, available spots, and current participants
- Search activities and filter them by category, difficulty, day, or time
- Switch between light and dark mode
- Log in as a teacher to register or unregister students

Activities may include a `difficulty` field set to `Beginner`, `Intermediate`,
or `Advanced`. Leave it out for activities suitable for all levels. In the
difficulty filter, **All** shows only activities without a specified level;
**Any level** shows activities regardless of their difficulty.

The included teacher accounts currently cannot log in: their stored passwords
use a different format from the one checked by the login endpoint.

## Development Guide

For detailed setup and development instructions, please refer to our [Development Guide](../docs/how-to-develop.md).

The application requires MongoDB running at `localhost:27017`. Activities and
teacher accounts are stored in the `mergington_high` database and sample data
is added when the collections are empty. Unlike the older description in the
guide, data is not stored in memory. For the current API endpoints, see
`http://localhost:8000/docs` while the application is running.
