# TripTweak: AI-Powered Personalized Travel Planning and Management System

## Project Information

  ------------------------------------------------------------------------
  Item                                Details
  ----------------------------------- ------------------------------------
  **Project Title**                   TripTweak: AI-Powered Personalized
                                      Travel Planning and Management
                                      System

  **Course**                          Generative AI

  **Course Code**                     25CS2207E

  **Academic Year**                   2026--2027

  **Branch**                          CSE

  **Team Number**                     32

  **Section**                         01

  **Supervisor**                      Gunturi S. Raghavendra

  **Repository Name**                 `KLH-CSE-2026-27-Team32-TripTweak`

  **Project Phase**                   Planning / Initial setup
  ------------------------------------------------------------------------

> **Before publishing:** Confirm the team number, section, supervisor
> details, and repository name with your Course Coordinator. Add or
> correct team-member details if your official Project Teams sheet
> differs.

## Team Members

    S. No. Name                             Roll Number
  -------- -------------------------------- -----------------
         1 Monisha Raghini Chelle           2520030537
         2 N. Sai Pranavi                   2520030514
         3 Add third member if applicable   Add roll number

Each team member should use their own GitHub account when contributing
to this repository.

## Abstract

Planning trips for families and groups can be difficult because
travelers may have different ages, interests, budgets, and available
time. TripTweak is proposed as an AI-powered travel planning and
management system that brings these activities together in one platform.

Through a Traveler Account, users will be able to register, add family
or group members, and enter details such as starting location,
destination preferences, travel date, available time, budget, and
interests. Using Generative AI, the system will suggest personalized
destinations, activities, and travel itineraries based on the
information provided. It will also support interactive maps,
calendar-based scheduling, estimated trip and per-person cost
calculations, saved destinations, trip history, and options to edit or
cancel planned trips.

A separate Admin Account will allow administrators to manage traveler
accounts, destinations, tourist attractions, activities, travel
categories, estimated costs, and website content. The system will
integrate Google Gemini API and Ollama to support cloud-based and
locally running AI models for personalized travel recommendations. React
and Vite will be used for frontend development, FastAPI for backend
services, MongoDB for application data management, and ChromaDB for
storing and retrieving relevant travel information.

The expected outcome is a centralized and user-friendly platform that
helps individuals, families, and groups plan trips more conveniently by
combining personalized recommendations, itinerary generation, budget
management, maps, and trip administration.

## Project Objectives

-   Provide separate Traveler and Admin accounts.
-   Collect trip requirements such as traveler ages, interests, budget,
    location, and travel dates.
-   Generate personalized trip suggestions and itineraries using
    Generative AI.
-   Provide map-based destination viewing and calendar-based trip
    scheduling.
-   Estimate total and per-person trip expenses.
-   Allow travelers to save, edit, and cancel trip plans.
-   Allow administrators to manage traveler accounts and travel
    information.
-   Explore cloud and local LLM integration using Gemini and Ollama.

## Main Features

### Traveler Account

-   Registration and login.
-   Traveler profile and family/group member details.
-   Age and interest selection.
-   Starting location, destination preferences, travel date, available
    time, and budget entry.
-   AI-generated destination suggestions and itineraries.
-   Interactive map and calendar-based scheduling.
-   Estimated budget and per-person expense calculation.
-   Saved destinations, trip history, trip editing, and cancellation.

### Admin Account

-   Admin login and dashboard.
-   Manage traveler accounts.
-   Add, update, and remove destinations and attractions.
-   Manage activities, travel categories, and estimated costs.
-   Manage destination information and website content.

## Planned Technology Stack

  Area                         Technology
  ---------------------------- ---------------------------
  Frontend                     React, Vite
  Backend                      Python, FastAPI
  Generative AI                Google Gemini API, Ollama
  Database                     MongoDB
  Vector Database              ChromaDB
  Version Control              Git, GitHub
  Development Environment      Visual Studio Code
  Containerization (planned)   Docker
  Cloud Deployment (planned)   AWS

The technology stack may be refined during implementation based on
project requirements and available resources.

## Repository Structure

``` text
TripTweak/
├── src/                 # Application source code
│   ├── frontend/        # React + Vite application
│   └── backend/         # FastAPI application
├── docs/                # Design documents and technical notes
├── data/                # Sample or permitted project data
├── results/             # Experiment outputs and evaluation results
├── reports/             # Abstract, reviews, and project reports
└── README.md            # Project overview and instructions
```

Do not upload private, personal, licensed, or confidential data. If
datasets are stored elsewhere, document their source and access
instructions in this repository.

## Setup and Execution Instructions

The following are planned development instructions. Update them to match
the actual folder names and commands after the application is
implemented.

### Prerequisites

-   Git
-   Python 3.10 or a compatible version required by the backend
    dependencies
-   Node.js and npm
-   MongoDB (local installation or an approved hosted instance)
-   Ollama (only if running a local model)
-   Google Gemini API key (for Gemini integration)

### 1. Clone the repository

``` bash
git clone <YOUR_GITHUB_REPOSITORY_URL>
cd KLH-CSE-2026-27-Team32-TripTweak
```

Replace `<YOUR_GITHUB_REPOSITORY_URL>` with the team's actual GitHub
repository URL.

### 2. Backend setup

``` bash
cd src/backend
python -m venv .venv
```

Activate the virtual environment:

**Windows PowerShell**

``` powershell
.venv\Scripts\Activate.ps1
```

**macOS / Linux**

``` bash
source .venv/bin/activate
```

Install backend dependencies after creating `requirements.txt`:

``` bash
pip install -r requirements.txt
```

Start the FastAPI development server using the actual application entry
point. For example, if the entry point is `main.py` and the FastAPI
object is named `app`:

``` bash
uvicorn main:app --reload
```

### 3. Frontend setup

Open a second terminal:

``` bash
cd src/frontend
npm install
npm run dev
```

Open the local URL displayed by Vite in the terminal.

### 4. Environment variables

Create a local `.env` file for required configuration, such as:

``` env
GEMINI_API_KEY=your_gemini_api_key
MONGODB_URI=your_mongodb_connection_string
```

Use the actual variable names expected by the application. Never commit
`.env` files, API keys, passwords, database credentials, or other
secrets. Add `.env` to `.gitignore`. A safe `.env.example` containing
placeholder values may be committed.

### 5. Ollama (optional local model)

Install Ollama from its official website and download a model supported
by the project. The model name and run command should be documented
after the team selects and tests the model.

## GitHub Contribution Guidelines

-   Every team member must contribute using their own GitHub account.
-   Make at least one meaningful commit per week.
-   Use clear commit messages describing the change.
-   Tag project review deliverables, for example:

``` bash
git tag review-1
git push origin review-1
```

Use the tags `review-2` and `final` for later approved milestones.

-   Keep the repository accessible to the supervisor and Course
    Coordinator.
-   Do not rename or transfer the repository after its URL is recorded
    in Section D without written approval from the Course Coordinator.
-   Maintain one repository for the team throughout the project.

## Current Project Phase Status

**Current Phase:** Planning and initial repository setup.

  Deliverable                  Status
  ---------------------------- ----------------------------------------------
  Project idea and title       Proposed
  Abstract                     Prepared for faculty review
  Team formation               Confirm against official Project Teams sheet
  GitHub repository            To be created / link to be added
  Application implementation   Not started
  Testing and evaluation       Not started
  Deployment                   Not started

Update this table as work is completed. Do not mark a feature as
completed until it has been implemented and tested.

## Security and Data Guidelines

-   Never commit API keys, passwords, tokens, or database credentials.
-   Keep `.env` out of Git using `.gitignore`.
-   Use sample or appropriately permissioned travel data.
-   Collect only the traveler information needed for trip planning.
-   Do not publish private user information in the repository.

## Project Links

-   **GitHub Repository:** Add repository URL here.
-   **Project Abstract:** Add the approved abstract under `/reports`.
-   **Project Documentation:** Add relevant documents under `/docs`.
