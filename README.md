<p align="center">
  <img src="docs/images/i3dlab-logo.png" alt="I3D LAB Logo" width="180" />
</p>

# I 3D LAB (backend)

[![Django](https://img.shields.io/badge/Django-3.2%2B-brightgreen)](https://www.djangoproject.com/)
[![Python](https://img.shields.io/badge/Python-3.8%2B-blue)](https://www.python.org/)

## Table of Contents
- [I 3D LAB (backend)](#i-3d-lab-backend)
  - [Table of Contents](#table-of-contents)
  - [Introduction](#introduction)
  - [Architecture & Tech Stack](#architecture--tech-stack)
  - [API Documentation](#api-documentation)
  - [3D Point Cloud Segmentation](#3d-point-cloud-segmentation)
  - [Installation](#installation)
    - [Prerequisites](#prerequisites)
    - [Steps](#steps)
  - [Configuration](#configuration)
    - [Environment Variables](#environment-variables)

## Introduction

A web-based collaborative 3D model configuration and AI processing platform.

## Architecture & Tech Stack

- **Framework:** Django 3.2+
- **Programming Language:** Python 3.8+
- **Database:** PostgreSQL
- **Other Libraries/Tools:** Django REST Framework, Swagger/OpenAPI

<p align="center">
  <img src="docs/images/architecture-tech-stack.png" alt="I3D LAB Architecture & Tech Stack" width="760" />
</p>

## API Documentation

<p align="center">
  <img src="docs/images/swagger-api-docs.png" alt="Swagger API Documentation (Models Endpoints)" width="760" />
</p>

## 3D Point Cloud Segmentation

<p align="center">
  <img src="docs/images/point-cloud-segmentation.png" alt="3D Heart Point Cloud Segmentation" width="760" />
</p>

## Installation

### Prerequisites

Ensure you have the following installed:

- Python 3.8+
- pip
- virtualenv (optional but recommended)
- create a database with 3dmodel name

### Steps

1. **Create and activate a virtual environment**
    ```sh
    python -m venv env
    source env/bin/activate  # On Windows use `env\Scripts\activate`
    ```

2. **Install dependencies**
    ```sh
    pip install -r requirements.txt
    ```

3. **Set up the database**
    ```sh
    python manage.py migrate
    ```

4. **Create a superuser**
    ```sh
    python manage.py createsuperuser
    ```

5. **Run the development server**
    ```sh
    python manage.py runserver
    ```

6. **Config image to 3d module**
```
# Install g++=9.3.0 in conda environment by
conda install gxx_linux-64=9.3.0
# Install torkit3d
git submodule update --init third_party/torkit3d && 
FORCE_CUDA=1 pip install third_party/torkit3d &&
# Install apex
git submodule update --init third_party/apex &&
pip install -v --disable-pip-version-check --no-cache-dir --no-build-isolation --config-settings "--build-option=--cpp_ext" --config-settings "--build-option=--cuda_ext" third_party/apex
```

## Configuration

### Environment Variables

Create a `.env` file in the project root and configure the following variables:

```env
# ------ Django Setting ------
SECRET_KEY="your-django-secret-key"
DEBUG=True
ALLOWED_HOSTS='127.0.0.1 localhost'

# ------ Postgresql Service ------
POSTGRES_DB='3dmodel'
POSTGRES_USER='your-postgres-user'
POSTGRES_PASSWORD='your-postgres-password'
POSTGRES_HOST='127.0.0.1'
POSTGRES_PORT='5432'

# ------ Video SDK Service ------
VIDEOSDK_API_KEY="your-videosdk-api-key"
VIDEOSDK_SECRET_KEY="your-videosdk-secret-key"
VIDEOSDK_API_ENDPOINT="https://api.videosdk.live/v2"

```

This README was generated with ❤️ by Mohammad Hosein Yaghoubi.

