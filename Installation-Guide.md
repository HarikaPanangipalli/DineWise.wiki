## Prerequisites

Before proceeding, ensure the following are installed on your system:<br />

Python 3.9 or above (for the backend)<br />
Node.js 16.x or above and npm (for the frontend)<br /> 
MongoDB 4.x or above (for the database)

## Clone the Repository

git clone https://github.com/your-repo/DineWise.git. <br />
cd DineWise. 

## Backend Setup

Create the virtual environment and install the dependencies. <br /> 
```bash 
python3 -m venv env
source env/bin/activate #macOS
activate #Windows

pip install -r requirements.txt.  #macOS
activate #Windows

pip install -r requirements.txt. 
```
## For configuring environment variables create .env file

```bash
MONGODB_URI=your_mongo_uri 
GOOGLE_API_CREDENTIALS=your_google_api_credentials 
OPENAI_API_KEY=your_openai_api_key  
```
## Frontend Setup

```bash
cd frontend 
npm install 
```
Material UI for better UI :
```bash
npm install @mui/material @emotion/react @emotion/styled
```
## Run the Application

### Starting the Backend server 

```bash

uvicorn app.main:app --host localhost --port 8000

```
### Frontend 

```bash 

npm start

```
## Access the Application

Open a browser and navigate to http://localhost:3000 to interact with the application <br />
The React frontend communicates with the FastAPI backend running at http://localhost:8000

## Troubleshooting
### Issue: 
Module not found when running backend commands. <br />
### Solution: 
Ensure the virtual environment is activated before running uvicorn. <br />
### Issue: 
React app doesn't start. <br />
### Solution: 
Ensure Node.js and npm are installed. Run ``` npm install ``` again if dependencies are missing.
