# ⚡ Smart Electricity Consumption Pattern Analyzer Using Machine Learning

🌐 **Live Demo:** https://electricity-analyzer.vercel.app/

## Project Description
A full stack web application that helps users understand their electricity usage, predict future consumption with a machine learning model, estimate energy cost, and keep a history of predictions that can be downloaded as CSV or PDF reports.

## Problem Statement
Households rarely know how factors such as temperature, number of occupants, and appliance usage affect their electricity consumption. Without this insight, it is hard to predict bills or reduce waste. This project predicts consumption from these factors and presents the results in a simple dashboard with cost estimates and savings potential.

## Objectives
- Predict electricity consumption (kWh) using a trained ML model
- Visualize daily and monthly consumption patterns
- Estimate daily, monthly, and yearly electricity cost
- Show potential savings from reducing consumption
- Store all predictions in an online Supabase (PostgreSQL) database
- Provide downloadable CSV and PDF reports
- Provide secure user registration and login

## Project Features
- 🤖 **ML Prediction:** enter temperature (°C), number of people, and appliance usage hours to get predicted consumption in kWh
- 📊 **Usage Dashboard:** average, highest, and lowest consumption, with daily and monthly usage charts
- 💰 **Energy Cost Calculator:** rate of ₹8 per unit, with estimated daily, monthly, and yearly cost and savings from a 10% reduction
- 🕘 **History:** all saved prediction records with date, inputs, and predicted value
- ⬇ **Reports:** download history as CSV or PDF
- 🔐 **Authentication:** user registration, login, and session management [add once implemented]
- 📱 Responsive design for desktop and mobile
- ✅ Input validation and error handling

## Technology Stack
| Layer | Technology |
|---|---|
| Frontend | [HTML, CSS, JavaScript / React], [Chart.js] |
| Backend | [Flask / Node.js + Express] |
| Machine Learning | [Python, scikit-learn, model name e.g. Random Forest Regressor] |
| Database | Supabase (PostgreSQL) |
| Authentication | Supabase Auth |
| Reports | [ReportLab / FPDF for PDF, csv module for CSV] |
| Deployment | Vercel |

## Frontend Architecture and Technologies
The frontend has four main pages sharing one navigation bar:

| Page | Route | Purpose |
|---|---|---|
| Home | `/` | Overview of features |
| Dashboard | `/dashboard` | Consumption summary, daily and monthly charts, cost calculator |
| Prediction | `/prediction` | Form to enter inputs and get a prediction |
| History | `/history` | Table of saved predictions with CSV and PDF download |
| Login / Register | `/login`, `/register` | Authentication [add once implemented] |

[Describe how the pages call the backend, e.g. form POST or fetch API, and which chart library renders the graphs.]

## Backend Architecture and Technologies
The backend handles routing, input validation, ML inference, database access, and report generation.

1. The user submits temperature, occupancy, and appliance usage hours.
2. The backend validates the inputs.
3. The trained ML model returns the predicted consumption in kWh.
4. The result is saved to Supabase and returned to the user.
5. The dashboard and history pages read aggregated and saved data from Supabase.

## Machine Learning Model
| Item | Details |
|---|---|
| Model | [e.g. Random Forest Regressor] |
| Library | [scikit-learn version] |
| Input features | Temperature (°C), Occupancy (number of people), Appliance usage (hours) |
| Target | Electricity consumption (kWh) |
| Training data | [Dataset source and number of rows] |
| Evaluation | [R² score, MAE, RMSE] |
| Model file | [model.pkl, loaded by the backend at startup] |

**Sample input and output**

| Temperature | Occupancy | Appliance Usage (hrs) | Predicted Consumption |
|---|---|---|---|
| 35 °C | 6 | 7 | 17.83 kWh |
| 23 °C | 4 | 5 | 13.20 kWh |
| 33 °C | 5 | 9 | 19.58 kWh |

## Supabase Database Integration
The application connects to an online Supabase PostgreSQL project using the Supabase client. The project URL and keys are read from environment variables and never committed to the repository. Every prediction is stored in and retrieved from Supabase.

## Database Schema / Tables

**`predictions`**
| Column | Type | Description |
|---|---|---|
| id | bigint (PK) | Auto-increment record ID |
| user_id | uuid (FK to auth.users) | Owner of the record [add with auth] |
| created_at | timestamptz | Date and time of prediction |
| temperature | numeric | Temperature in °C |
| occupancy | integer | Number of people |
| appliance_usage | numeric | Appliance usage in hours |
| predicted_consumption | numeric | Predicted consumption in kWh |

[Add other tables if you have them, e.g. `profiles` with role, and an ER diagram screenshot.]

## Authentication and Authorization
- Registration and login with Supabase Auth (email and password)
- Session management with JWT tokens
- Row Level Security on `predictions` so each user can read and write only their own rows
- Role-based access: `user` and `admin` [if implemented]
- Protected routes redirect unauthenticated users to the login page

## API Endpoints and Documentation
| Method | Endpoint | Description |
|---|---|---|
| GET | `/` | Home page |
| GET | `/dashboard` | Dashboard with summary, charts, and cost calculator |
| GET | `/prediction` | Prediction form |
| POST | `/prediction` | Submit inputs, run the ML model, save the result |
| GET | `/history` | List saved predictions |
| GET | `/download-csv` | Download history as a CSV file |
| GET | `/download-pdf` | Download history as a PDF file |
| POST | `/register` | Register a new user [add once implemented] |
| POST | `/login` | Log in [add once implemented] |
| POST | `/logout` | Log out [add once implemented] |

[Confirm the method and path of the prediction submit endpoint, and add a sample request and response.]

## AI Integration Details
Not applicable. This project uses a machine learning model trained by the author and does not use an external AI API or LLM. [If your faculty classifies this as AI Integration, expand the Machine Learning Model section above with model version, architecture, and documentation links.]

## Project Folder Structure
```
electricity-analyzer/
├── frontend/ (or templates/ and static/)
│   ├── css/
│   ├── js/
│   └── pages/ (home, dashboard, prediction, history, login, register)
├── backend/
│   ├── app.py (or server.js)
│   ├── routes/
│   ├── services/
│   │   ├── prediction.py
│   │   └── reports.py
│   └── supabase_client.py
├── ml/
│   ├── train_model.py
│   ├── dataset.csv
│   └── model.pkl
├── database/
│   └── schema.sql
├── screenshots/
├── .env.example
├── requirements.txt
└── README.md
```
[Adjust to match your real folders.]

## Installation and Setup Instructions
1. Clone the repository
   ```bash
   git clone [your-repo-link]
   cd electricity-analyzer
   ```
2. Install dependencies
   ```bash
   pip install -r requirements.txt
   ```
3. Create a project at https://supabase.com and run `database/schema.sql` in the SQL Editor.
4. Copy `.env.example` to `.env` and fill in your Supabase values.
5. (Optional) Retrain the model
   ```bash
   python ml/train_model.py
   ```
6. Start the application
   ```bash
   python backend/app.py
   ```
7. Open http://localhost:5000

## Environment Variables Configuration
Create a `.env` file in the project root:
```
SUPABASE_URL=your_supabase_project_url
SUPABASE_KEY=your_supabase_anon_key
SECRET_KEY=your_session_secret
```
⚠️ Never commit `.env`. Only `.env.example` with empty values should be in the repository.

## Application Screenshots
| Home | Dashboard |
|---|---|
| ![Home](screenshots/home.png) | ![Dashboard](screenshots/dashboard.png) |

| Prediction | History |
|---|---|
| ![Prediction](screenshots/prediction.png) | ![History](screenshots/history.png) |

| Login | Register |
|---|---|
| ![Login](screenshots/login.png) | ![Register](screenshots/register.png) |

## Deployment Details
- **Hosting:** Vercel
- **Live URL:** https://electricity-analyzer.vercel.app/
- **Database:** Supabase (hosted PostgreSQL)
- Environment variables are configured in the Vercel project settings.

## Future Enhancements
- Smart meter and IoT sensor integration for live readings
- More accurate models trained on larger real-world datasets
- Appliance-wise consumption breakdown
- Electricity slab tariff calculation and bill forecasting
- Email or SMS alerts for high usage
- Admin analytics across all users

## References and Documentation
- [Supabase Documentation](https://supabase.com/docs)
- [scikit-learn Documentation](https://scikit-learn.org/stable/)
- [Vercel Documentation](https://vercel.com/docs)
- [Chart.js Documentation](https://www.chartjs.org/docs/)
- [Dataset source: add link]

## Author
[Your Name] | PRN: [Your PRN] | Section: [Sec 5 / 6 / 7]
[LinkedIn profile link] | [GitHub profile link]
