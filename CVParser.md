# Installation & Setup
## Environment setup
- Ruby 2.7.3  
- Rails 6.1.7.5  
- PostgreSQL
---

1. Start by cloning the repository and moving into the project directory:
```
git clone https://github.com/smaria03/cvparser-backend.git
cd cvparser-backend
```

2. Then install Ruby dependencies with Bundler:
```
bundle install
```

3. Set up the database (create + migrate):
```
rails db:create
rails db:migrate
```

4. Make sure you have Poppler installed:
```
brew install poppler
```

5. Set up Google credentials

First, create a new project in Google Cloud Console:
- Go to https://console.cloud.google.com/
- Click on "Select a project" → "New Project"
- Give it a name (e.g., CVParser) and create it
- Make sure you have this project selected before continuing with the next steps

### a) Service Account (for writing data into Google Sheets)
- In Google Cloud Console, create a *Service Account*  
- Enable the *Google Sheets API*  
- Download the JSON key file and place it in *config/credentials/*  
- Make sure the file name matches the one expected in *lib/google_sheets_writer* 
- Share your target Google Sheet with the Service Account email, giving it Editor access

### b) OAuth Client (for uploading and reading CVs from Google Drive)
- In Google Cloud Console → APIs & Services → Credentials:  
  - Create *OAuth Client ID* with type Web Application  
  - Add this redirect URI: *http://localhost:3000/oauth2/callback*  
- Download the JSON file and place it here: *config/credentials/oauth_client_secret.json*

### c) Candidates folder in Google Drive
- Create a folder named *Candidates* in your Google Drive  
- Copy the folder ID from the URL 
- Update the constant in *app/controllers/api/cvs_controller.rb*: *CANDIDATES_FOLDER_ID = '<FOLDER_ID>'*

6. Generate OAuth tokens

- Start the Rails server locally:  
```
rails server
```
- Open the following URL in your browser: *http://localhost:3000/oauth2/authorize*
- Sign in with your Google account and approve the requested permissions
- After approval, a file *tokens.yaml* will be generated automatically in:  *config/credentials/tokens.yaml*

Note:  
If the app is still in Testing mode in Google Cloud Console, you must add your Google account under:  *OAuth consent screen → Test users*

## Frontend Setup
1. Clone the frontend repository:
```
git clone https://github.com/smaria03/cvparser-frontend.git
cd cvparser-frontend
```

2. Install the dependencies:
```
yarn install
```

3. Start the frontend application:
```
yarn dev -p 3001
```

4. Open the app in your browser: *http://localhost:3001/*

# Usage

## 1. Upload a CV  
1. Start both backend (*rails server*) and frontend (*yarn dev -p 3001*).  
2. Go to the frontend app: *http://localhost:3001* 
3. Use the *Upload CV* form to select a PDF file.  
4. Click *Upload*.  

- The CV is uploaded to your Google Drive, inside the *Candidates* folder.  
- The app extracts data (name, email, experiences, skills, etc.) from the PDF.  
- The extracted summary is displayed in the frontend.  

## 2. Save data to Google Sheets  
1. After uploading, you can review the extracted summary in the frontend.  
2. Select a target Google Sheet.  
3. Click *Save to Excel*.  

- A new row will be added to the selected sheet with candidate details:  
  - Name  
  - Email  
  - Applied For  
  - Google Drive Link
  - Experience years  
  - Skills  

## 3. API Documentation (Swagger)  
1. Make sure the backend server is running:  
```
rails server  
```
2. Open Swagger UI in your browser: *http://localhost:3000/api-docs*

