# FastAPI Blog Learning Project

This is a learning project built with FastAPI to practice backend fundamentals, server side rendering, and static asset handling.

The project focuses on understanding FastAPI structure, routing, and template rendering rather than building a production ready blog.

## Features

- FastAPI application setup
- Basic HTTP routes
- Jinja2 templates
- Static files (CSS, images)

## Run Locally

```bash
python -m venv .venv
source .venv/bin/activate
pip install fastapi uvicorn
uvicorn main:app --reload
