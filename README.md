![Logo](figures/MovieForceLogo.png)

# Predicting Movie Ratings with Low-Rank Matrices - MovieForce
![Hero](figures/hero.png)

#### Findings

Our model for the MovieForce application, "Scipy Iterative SVD", produces an RSME of 0.932 with 5 hidden factors and 5 iterations, making it the second best model of all the tested models.

## The Question 

In our project, we sought to answer the question "Can you predict what someone will like from what everyone else likes?"  

## The Idea 

Within our procedure we used an iterative form of SVD using the SciPy Python library (scipy.sparse.linalg.svds). In essence, this function breaks our larger matrix down into three dense matrices which represent how strongly users relate to the hidden patterns, the importance of each of the hidden patterns, and how each movie relates to these hidden patterns. These hidden patterns are more formally referred to as latent factors; SVD does not explicitly state what these are, however, we know that they have effects on user preferences or movie popularity. From our earlier research, we discovered that five hidden factors produced the best RSME value. 

After SVD has been performed and we receive our three matrices, we can multiply them again to get an approximation of our matrix. It is important to note that this will contain approximations for both the predicted and the user provided ratings.

Next, we begin the iterative process, resetting the ratings provided by the users to their original values, and replacing the ratings which were empty with their approximated values. This process is repeated 5 times. The last step in the process is to add back the baseline matrix to the residual matrix we received from the iterative SVD process. The baseline was comprised of adding the global average, the user's rating bias, and the movie's rating bias. We subtract the baseline from the original ratings before beginning the process.

Finally, we store the predictions and later inject them into our original database to be shown alongside the user's submitted ratings.  

### About the implementation  

Computationally, we used an SQLite database which at its base is a copy of the MovieLens database. This was intentional to provide enough ratings to perform the svd. Users of the MovieForce application will have the functionality to create new profiles and provide ratings for themselves.  

This SQLite database, in addition to having tables for movies, users, and predictions later, includes tables for posters and genres. This posters were gathered from a GitHub repository, created by user 'babu-thomas', providing the poster links for each movie within the MovieLens database; **do note that all links are not valid, so some posters may not load on the frontend interface**. The genres table was later extracted from the MovieLens database and added back to our SQLite database. 
 
The SQLite database is also connected to a REST API built using the Flask framework. This API fetches records from within our database so that they may be displayed properly on the frontend. The advantage of an API is that one does not have to constantly read and write to the database directly.  

Lastly, using the React and Vite frameworks, we created a frontend interface which allows the signed-in user to rate movies using a 5-star system and view their recommendations. It also allows for basic genre sorting and a search feature.  

One may notice that the predicted ratings are sorted from the highest to lowest values as well as them being decimals; this was made intentional as rounding could produce discrepancies in the data (i.e. a 3.5 would improperly be rounded to a 4, reducing accuracy).  

## Results

1. **[Low rank beats averages, but only with the baseline
subtracted.]** On validation data, running the SVD on the raw ratings gave an RMSE of 0.9934, worse than the user + movie effects baseline (0.9731), but subtracting that baseline first lowered it to 0.9492; the final iterative SVD reached a test RMSE of 0.9286 with just 2 factors, compared with 0.9545 for the baseline.
![Test error against k](figures/rmse_vs_k.png.png)
2. **[What it learned.]** Without being told any genres, the SVD found a "sci-fi and adventure vs. romance and family comedy" factor, and from just 10 of my ratings it moved Star Trek: The Wrath of Khan up by 0.17 and Liar Liar down by 0.21.
3. Results (MovieForce App)
We used SciPy's iterative truncated SVD with K = 5 latent factors (K is the number of hidden factors the model learns) and n = 5 iterations. On the held-out test set, the model achieved an RMSE of 0.9321 on the 0.5–5 star scale, so its predicted ratings were off by a little under one star on average.


## Limitations

+ **Lower Ratings can Ressult in Less Accurate Recommendations -** Users who have lower amounts of ratings can recieve less accurate predictions
+ **Computationally Expensive -** Our methodology requires the user to re-run the iterative SVD each time the ratings have been updated to get the most up-to-date recommendations. This is expensive because the process is ran on the entire database; it will continue to become more expensive as the amount of users and ratings increase. 
+ **Database Size -** The database is already large, containg over 1 million ratings. Its size will only contiue to increase as the number of ratings and users increase
+ **Prediction Limitations -** We only predict based on user ratings. Perhaps there are other characteristics of movies we could've taken into account for predictions. 
## How to Run it (Notebook specific)
Open any notebook in `notebooks/`, click "Open in Colab", then
Runtime -> Run all. Each notebook downloads the data itself.
Our functions are in `src/evaluate.py` and `src/models.py`.

## How to Run it

NOTE: It is recommended that you clone this repository on your local machine before you begin.

### Prerequisites

- Python 3.11 or 3.12 (recommended)
- Node.js LTS (https://nodejs.org)
- npm (included with Node.js)
- Git

### Install Dependencies

Run the following commands from the repository root.

#### Windows (PowerShell)

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install -r src/backend/requirements.txt
cd src/frontend
npm install
```

#### macOS/Linux

```bash
python3 -m venv .venv
source .venv/bin/activate
python3 -m pip install -r src/backend/requirements.txt
cd src/frontend
npm install
```

### Obtain a Copy of the Database (Optional)

First, you must download a copy of the MovieLens 100k dataset and place it into the 'src' folder. Do not extract the zip file.

Below is the list of commands one must run to receive a fresh copy of the database with the initial predicted ratings 

#### Windows (PowerShell)

Run the following commands from the repository root
with the virtual environment activated.

```powershell
cd src/backend
python create_database.py
python import_movie_genres.py
cd ..
python build_svd_predictions.py
python import_svd_predictions.py
```

#### macOS/Linux

Run the following commands from the repository root
with the virtual environment activated.

```bash
cd src/backend
python3 create_database.py
python3 import_movie_genres.py
cd ..
python3 build_svd_predictions.py
python3 import_svd_predictions.py
```

### Run the Application

Use two separate terminals, starting from the repository
root in each terminal.

#### Terminal 1: Backend

Windows:

```powershell
.venv\Scripts\Activate.ps1
python src/backend/app.py
```

macOS/Linux:

```bash
source .venv/bin/activate
python3 src/backend/app.py
```

The Flask backend runs here and can be checked by the following link:

http://localhost:5001

#### Terminal 2: Frontend

```bash
cd src/frontend
npm run dev
```

Open the URL displayed in the terminal, typically:

http://localhost:5173

Both terminals must remain running while using the
application.

### Regenerating Predictions 

Run this after new ratings are added (stop the backend first and ensure that you are in the Pythoin virtual enviornment):

macOS/Linux:

```bash
python3 src/build_svd_predictions.py --db src/backend/movielens.db --output svd_predictions.npz
python3 src/import_svd_predictions.py --db src/backend/movielens.db --npz svd_predictions.npz
```

Windows:

```powershell
python src/build_svd_predictions.py --db src/backend/movielens.db --output svd_predictions.npz
python src/import_svd_predictions.py --db src/backend/movielens.db --npz svd_predictions.npz
```

## Data and references

- MovieLens 100K, GroupLens Research (https://grouplens.org/datasets/movielens/100k/). Not included here, as required by its license.
- MovieLens 100k Posters, babu-thomas (https://github.com/babu-thomas/movielens-posters)
- F. M. Harper and J. A. Konstan (2015), The MovieLens Datasets: History and Context, ACM TiiS 5(4).
- C. Eckart and G. Young (1936), The approximation of one matrix by another of lower rank, Psychometrika 1, 211-218.

## Use of AI tools

Generative AI was used to aid group members in the creation of the MovieForce project. ChatGPT was used for the backend trained off of previous code created by Julius Parker involving backend development. Claude was used in frontend which was created by Michael Mercer. AI was not used in the Notebooks as they were provided by the professor and students were only tasked with adding comments explaining them. The methodologies and decisions on project procedures remain original, created by the group members.

## About
Michael Mercer and Julius Parker, MATH 344L, University of South Carolina, Fall 2026.
