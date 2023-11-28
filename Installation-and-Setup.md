# Steps for setting up the repository and running the web app

**Step 1:**
  **Git Clone the Repository** 
  
    git clone https://github.com/tanmaypardeshi/PopcornPicks.git
    
  (OR) Download the .zip file on your local machine from the following link
  
    https://github.com/tanmaypardeshi/PopcornPicks

**Step 2:**
   **Install the required packages by running the following command in the terminal** 
   
    pip install -r requirements.txt

**Step 3:**
    **Get a TMDB API KEY** : [Click here for the TMDB Website](https://www.themoviedb.org/signup)
    
    To get an API from TMDB:
    * Signup to your https://www.themoviedb.org/signup
    * Under the Account icon, click Settings.
    * On the API page, click on the link under the Request an API Key section.
    * Register an API key.
    * Agree to the terms of use and fill in the required information.
    
**Step 4:**
    **Create a `.env` file with your TMDB API Key. Note that the .env file must be in the src folder.**
     
     # .env
     TMDB_API_KEY=YOUR_TMDB_API_KEY
     
**Step 5:**
    **Run the following commands to set up the database**

    cd app
    python init_db.py

**Step 6:**
    **Run the following command in the terminal(Inside app)**

    python run.py
    
**Step 7:**
    **Open the URL in your browser:**  

      http://127.0.0.1:8000/