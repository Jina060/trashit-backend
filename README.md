TrashIt – Smart Waste Collection Web Application

TrashIt is a subscription-based waste collection platform that connects households and businesses with local trash collectors. The platform makes waste management more efficient through on-demand, weekly and monthly trash collection subscriptions, AI chatbot support, map previews, and location-based matching.

FEATURES

Subscription Plans – On-demand, weekly, and monthly collection options

AI Chatbot – Instant support for clients and trash collectors

Map Preview – Displays the clients location on a map and send coordinates to the backend

Location-Based Matching – Matches clients with nearby collectors based on received coordinates

Collector Dashboard – Calendar & optimized schedules for pickups

Rating System – clients can rank collectors for better service

Backup Collector – Assigns another collector if the main one is unavailable


TECH STACK

Frontend: React, Tailwind CSS

Backend: Django REST Framework (Python)

Database: MySQL

Authentication: JWT (Django SimpleJWT)

AI/Chatbot: Python (transformers, sentence-transformers, Logistic regression, supervised learning)

APP SCREENSHOTS

### Landing  Page
![landing page screenshot](docs/Landing%20Page%20(Hero%20Section).png)

### Landing  Page
![landing page screenshot](docs/Landing%20page%20scroll%201.png.png)

### Landing  Page
![landing page screenshot](docs/Landing%20page%20scroll%20review%20carousel.png)

### Landing  Page
![landing page screenshot](docs/Landing%20page%20footer.png)

### Onclick get started role choices
![onclick popup screenshot](docs/onclick%20Get%20started%20role%20choice%20popup.png)

### signup page  Page
![signup page screenshot](docs/Signup%20page%20based%20on%20role.png)

### Active signup Page
![signup screenshot](docs/Active%20signup%20page.png)

### Login  Page
![login page screenshot](docs/Login%20page.png)

### Clients Dashboard
![Client's dashboard screenshot](docs/Client's%20Dashboard.png)

### AI Chatbot support
![AI Chatbot support screenshot](docs/AI%20chatbot.png)

### More AI Page
![AI page screenshot](docs/AI%20chatbot%202.png)

### schedule pickup step 1 Page
![landing page screenshot](docs/schedule%20pickup%20step%201(subscription)%20(2).png)

### step 2 Page
![step 2 screenshot](docs/Schedule%20pickup%20step%202%20(date%20and%20time).png)

### step 3 Page
![step 3 screenshot](docs/step%203%20input%20client%20loaction%20and%20map%20preview.png)

### step 4 Page
![step 4 screenshot](docs/Step%204%20sugest%20nearby%20collectors.png)

### step 5 Page
![landing page screenshot](docs/Step%205%20summary%20of%20all%20steps%20and%20pay.png

### collector dashboard Page
![collector screenshot](docs/colletor's%20dashbpard.png)

Installation & Setup
Clone the repo
git clone https://github.com/Jina060/Trashit-project.git
cd Trashit-project

Backend Setup (Django)
cd trashit-backend
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver

Frontend Setup (React)
cd trashit
npm install
npm start
npm run dev


Environment Variables
.env file in trashit-backend

STATUS

This project is under active development as part of my final-year software engineering project which I defended in July 2025. Core features are functional locally.
Planned features include real-time tracking of collectors and mobile payment integration using Pawapay payment gateway.

AUTHOF

Kumfa Jina Besibang

linkedin.com/in/kumfa-jina 

github.com/Jina060