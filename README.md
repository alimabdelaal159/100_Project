# Movie Guide App

**Day #1** of my 100 Projects challenge.

A small web app where you type a movie name and get its details: poster, IMDb rating, year, runtime, genres, plot and cast. Built with plain HTML, CSS and JavaScript, using the [OMDb API](https://www.omdbapi.com/) for the data.

## What it does

- Search any movie by title.
- Shows the poster, title, IMDb rating, age rating, release year, runtime and genres.
- Shows the plot and the main cast.
- Shows a clear message if the field is empty, the movie is not found, or the request fails.
- Loads a default search (`MR Robot`) when the page opens, so you see a result right away.

## Built with

- HTML and CSS (Poppins font from Google Fonts)
- Vanilla JavaScript, using `fetch` to call the API
- OMDb API

## Run it locally

1. Clone the repository:
   ```bash
   git clone https://github.com/alimabdelaal159/100_Project.git
   cd 100_Project
   ```
2. Get a free API key from [omdbapi.com/apikey.aspx](https://www.omdbapi.com/apikey.aspx).
3. Put your key in `key.js`:
   ```js
   key = "YOUR_OMDB_API_KEY";
   ```
4. Open `index.html` in your browser and search for a movie.

## Project structure

```text
index.html      page structure: search box, button and results area
style.css       layout and styling
index.js        calls the OMDb API and renders the movie details
key.js          holds the API key
star-icon.svg   rating star icon
```

## Author

Ali Abdelaal, Digital Transformation Engineer. [GitHub profile](https://github.com/alimabdelaal159)
