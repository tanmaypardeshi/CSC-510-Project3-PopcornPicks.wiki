# Newly Added Backend Functions

## [routes.py](https://github.com/tanmaypardeshi/PopcornPicks/blob/master/app/src/routes.py)

### login()
**Renders to the login page of the web-app. Also checks to see if the input username and password match a real user's. If so, the function will log the user in and send them to the movie search page. If the username or password is invalid, this function will re-render the login page with an error message.**

![Login Page](https://github.com/tanmaypardeshi/PopcornPicks/blob/master/asset/login.gif)

### signup()
**Renders to the signup page of the web app. Also checks to see if the user inputted already exists. If so, the function will re-render the signup page and give an error message letting the user know. If the new user signup is valid, then the user will be signed in and the the search page will be rendered.**

![Signup Page](https://github.com/tanmaypardeshi/PopcornPicks/blob/master/asset/signup.gif)

### logout()
**Logs the current user out.**

### chat_page()
**Renders the chat room page.**

![Chat Room Page](https://github.com/tanmaypardeshi/PopcornPicks/blob/master/asset/ChatRoom.gif)

### show_connection(data)
**Prints a message out on the server side showing that a user has connected. The "data" parameter is just a string that says 'Connection Successful'**

### broadcast_message(data)
**Takes a chat message sent by a user, and broadcasts it to all clients on the chat room page. The "data" parameter is a dictionary that holds both the sender's username and the message being sent ie {'username':{some username}, 'msg':{string message}}.**

### profile_page()
**This function puts together all the reviews the logged-in user has made and renders those reviews on their profile page.**

![Profile Page](https://github.com/tanmaypardeshi/PopcornPicks/blob/master/asset/profile.gif)

### post_review()
**Posts a review linked to the current user to the database. If the movie doesn't exist in the current movie database, this function will actually add the new movie to the database!**

![Review Page](https://github.com/tanmaypardeshi/PopcornPicks/blob/master/asset/review.gif)

### get_poster_url()
**Retrieve the poster URL for the recommended movie based on IMDb ID**

### fetch_poster_url(imdb_id)
**Fetch the poster URL for a movie from The Movie Database (TMDB) API**

![Move Poster](https://github.com/tanmaypardeshi/PopcornPicks/blob/master/asset/movie_poster.gif)

### movie_page()
**Renders the movie page with all the movie reviews in the web app database.**

![Movies Page](https://github.com/tanmaypardeshi/PopcornPicks/blob/master/asset/movies-list.gif)

### new_movies()
**Watch the cinema of tomorrow! 🚀🎬 Explore the latest and upcoming movie titles in a glance on our New Movie Page. Dive into the reel excitement and stay ahead in the movie game! 🌟🍿**

![New Movies Page](https://github.com/tanmaypardeshi/PopcornPicks/blob/master/asset/new_movies.gif)

---

## [models.py](https://github.com/tanmaypardeshi/PopcornPicks/blob/master/app/src/models.py)

### load_user()
**Returns the current user.**

---


# Older Version Backend Functions
### landing_page()
**Renders to the landing page of the web-app**

### search_page()
**Render to the search page of the web-app**

### predict()
**Returns movie recommendations on the basis of user-input movies**

### search()
**Returns top-10 movie searches for an input string in the search box**

### feedback()
**Handles user feedback submission**

### send_mail()
**Handles user feedback submission and mails the results**

### success()
**Renders to the success page**

## [utils.py](https://github.com/adipai/PopcornPicks/blob/master/src/recommenderapp/utils.py)

### create_colored_tags(genres)
**Utility function to create colored tags for different movie genres**<br/>
**Input: Movie genres;<br/> Output: Colored tags for those genres**

### beautify_feedback_data(data)
**Utility function to beautify the feedback json containing predicted movies for sending in email**<br/>
**Input: Data obtained from frontend in json format;<br/> Output: Beautified data dictionary containing movies grouped by watchlist category**

### create_movie_genres(movie_genre_df)
**Utility function for creating a dictionary for movie-genres mapping**<br/>
**Input: Data frame of movies.csv;<br/> Output: Dictionary of movies-genres mapping**

### send_email_to_user(recipient_email, categorized_data)
**Utility function to send movie recommendations to user over email**<br/>
**Input : email of recipient_email and output of [beautify_feedback_data](https://github.com/adipai/PopcornPicks/wiki/Backend/_edit#beautify_feedback_datadata);<br/> Output: Sends email for valid email, otherwise raises exception in the server logs**<br/>


## [search.py](https://github.com/adipai/PopcornPicks/blob/master/src/recommenderapp/search.py)
**Class that handles the search feature of the landing page.**

### starts_with(word)
**Function to check movie prefix**<br/>
**Input : word/initial character(s);<br/> Output : List of movies having that prefix**<br/>

### anywhere(word, visited_words)
**Function to check visited words**<br/>
**Input : Word and visited words;<br/> Output : Words that have not been visited**<br/>

### results(word)
**Function to serve the result render**
**Input : A word/initial character(s);<br/> Output : All titles starting with the given prompt.**<br/>

### results_top_ten(word)
**Function to get top 10 results**
**Input : A word/initial character(s);<br/> Output : Top 10 titles starting with the given prompt (taken from [results](https://github.com/adipai/PopcornPicks/wiki/Backend/_edit#resultsself-word))**<br/>

## Item_based.py
**Recommends movies to a user based on their past preferences and the preferences of users with similar tastes. Item-Item Collaborative Filtering (CF) is used to recommend similar movies based on user input. For example, if Joseph enjoyed Seven and Shutter Island, PopcornPicks might suggest The Prestige and Inception.**

### recommend_for_new_user(user_rating)
**Generates a list of recommended movie titles for a new user based on their selections via item-item based CF.**
