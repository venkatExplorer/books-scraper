Books to Scrape – Web Scraping Project (Python)

This project is a hands-on Python application built to practice real-world web scraping techniques. Using Requests, BeautifulSoup, and Pandas, the script collects information about books from the public demo site Books to Scrape.
It extracts details such as the book title, numeric rating, price, and stock availability, and organizes them neatly in a Pandas DataFrame for easy analysis or export.

Tech Stack
Python – core programming language
Requests – fetches web pages
BeautifulSoup (bs4) – parses HTML and extracts data
Pandas – structures and manages scraped data

How It Works

Sends an HTTP request to the target webpage.
Parses the HTML using BeautifulSoup to locate each book’s container.

Extracts key fields such as:

Book title
Star rating (converted from text to numeric)
Price
Availability status

Compiles the scraped data into a Pandas DataFrame.

Running the Script
Install the dependencies using: pip install -r requirements.txt
Execute the script with: python books_scraper.py
The program will print the first few rows of the collected data.

Sample Output
Book Name | Rating | Price | Availability
A Light in the Attic | 3 | £51.77 | In stock

Disclaimer
This scraper interacts only with the “Books to Scrape” demo website—no personal or restricted data is accessed. The project was created purely for learning and educational purposes.

What I Learned
How HTTP requests and responses work in Python
How to explore and interpret web page HTML structures
Extracting data from tags, attributes, and CSS classes
Organizing and cleaning data using Pandas

Future Enhancements
Add pagination support to fetch data from multiple pages
Save results to CSV or Excel
Implement better error handling
Convert the script into modular, reusable functions
Author: Venkat
A Python and data enthusiast exploring web scraping fundamentals through practical, real-world projects.

