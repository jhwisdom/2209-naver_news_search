# Naver News Search

A small Flask web app that collects news search results from Naver, a major Korean search portal. I wrote it in October 2022.

You enter one keyword, a start page and a page limit. The app requests the Naver news search pages for that keyword and lists every article it finds in a table with the newspaper, the date, the title and a link to the article.

## How it works

- `naver.py` builds the search URL, goes through the result pages and reads each article with Beautiful Soup.
- `main.py` is the Flask app with the start page (`/`) and the result page (`/search`).
- `save2file.py` writes the results to a CSV file.
- `templates/` holds the two HTML pages, styled with Pico CSS.

## How to run

Python 3.9 was used.

```
pip install -r requirements.txt
python main.py
```

Then open http://127.0.0.1:5000 in a browser.

The `Procfile` and `runtime.txt` were added for a deployment on Heroku with gunicorn.

## Limits

- The "Export to file" link on the result page does not work at the moment. The `/export` route still refers to a temporary result store that was removed in the last commit.
- The scraper depends on the HTML class names Naver used in 2022. Naver has probably changed its page structure since then, so the search may return no results now.
- Requests are sent one after another without a delay or retry, so a large number of pages is slow.
- The project is not maintained anymore.
