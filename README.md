# Monorepo with Django Backend and Svelte Frontend

This repository contains a monorepo with a Django backend and a Svelte frontend.

## Backend (Django)

To set up and run the backend, follow these steps:

1.  Navigate to the `backend` directory:
    ```bash
    cd backend
    ```

2.  Create a Python virtual environment:
    ```bash
    python3 -m venv venv
    ```

3.  Activate the virtual environment:
    ```bash
    source venv/bin/activate
    ```

4.  Install the required dependencies:
    ```bash
    pip install -r requirements.txt
    ```

5.  Run the Django development server:
    ```bash
    python manage.py runserver
    ```

## Frontend (Svelte)

To set up and run the frontend, follow these steps:

1.  Navigate to the `frontend/wiki_frontend` directory:
    ```bash
    cd frontend/wiki_frontend
    ```

2.  Install the required dependencies:
    ```bash
    npm install
    ```

3.  Run the Svelte development server:
    ```bash
    npm run dev
    ```
