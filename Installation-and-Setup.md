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
    **Get a TMDB API KEY**
    
    To get an API from TMDB:
    *Signup to your [TMDB account](https://www.themoviedb.org/signup)
    *Under the Account icon, click Settings.
    *On the API page, click on the link under the Request an API Key section.
    *Register an API key.
    *Agree to the terms of use and fill in the required information.
    
    To get an API from TMDB:
<ul>
    <li>Signup to your <a href="https://www.themoviedb.org/signup" style="text-decoration:none; color: inherit;">TMDB account</a></li>
    <li>Under the Account icon, click Settings.</li>
    <li>On the API page, click on the link under the Request an API Key section.</li>
    <li>Register an API key.</li>
    <li>Agree to the terms of use and fill in the required information.</li>
</ul>

**Step 4:**
    **Create a `.env` file with your TMDB API Key**
     
     # .env
     TMDB_API_KEY=YOUR_TMDB_API_KEY
     
**Step 5:**
    **Run the following commands to set up db**

    cd app
    python init_db.py

**Step 6:**
    **Run the following command in the terminal(Inside app)**

    python run.py
    
**Step 7:**
    **Open the URL in your browser:**  

      http://127.0.0.1:8000/

**NOTE: For the email notifier feature - create a new gmail account, replace the sender_email variable with the new email and sender_password variable with its password (2 factor authentication) in the utils.py file (function: send_email_to_user(recipient_email, categorized_data)).**