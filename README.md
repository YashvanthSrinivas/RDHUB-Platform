# RDHUB Platform

Central repository for the R-D-HUB research collaboration platform.  
This repository provides an overview of the system, along with links to the frontend and backend codebases.

## Overview

R-D-HUB is a platform designed to help researchers collaborate, upload papers, manage profiles, and interact using integrated AI tools.  
It consists of two main components:

### Frontend
A modern React + Vite application that provides the user interface for the platform.

Repository: https://github.com/YashvanthSrinivas/R-D-HUB-Frontend-

### Backend
A Django REST API that handles authentication, research paper storage, profile management, and AI-based assistance.

Repository: https://github.com/YashvanthSrinivas/R-D-HUB-Backend-

## Features

- User authentication (JWT-based)
- Researcher profile creation and update
- Research paper upload and management
- Collaboration request workflow
- AI-assisted query endpoint
- IEEE research paper search proxy endpoint
- Media upload support

## How to Run the Project

### 1. Clone Frontend
```
git clone https://github.com/YashvanthSrinivas/R-D-HUB-Frontend-.git
cd R-D-HUB-Frontend-
npm install
npm run dev
```

### 2. Clone Backend
```
git clone https://github.com/YashvanthSrinivas/R-D-HUB-Backend-.git
cd R-D-HUB-Backend-
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```

## Project Structure
```
RDHUB-Platform/
│
├── (This README)
├── Frontend Repo → React/Vite App
└── Backend Repo → Django REST API
```

## Purpose of This Repository

This repo acts as a **central portfolio entry point**.  
It provides:

- High‑level overview of the system  
- Links to the actual code repositories  
- Instructions for running the entire platform locally  

Useful for hiring managers, collaborators, and code reviewers.

