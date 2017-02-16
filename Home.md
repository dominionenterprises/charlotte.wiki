Welcome to the blessed-charlotte wiki!

https://docs.google.com/document/d/1N4LGDlacGs5woCnKOIP5JWf_a4y2dCdrjfjuvnkeSAE/edit#heading=h.5rnckk8hx7yp

Charlotte Webcrawler

Our Charlotte Webcrawler is a program made not just with programmers in mind, but also those who want an easy way to automate their internet experience. Charlotte has eight  More specifically, it’s a great open source and multipurpose tool.
Ideally Charlotte will be small and have only a few, but massively useful features.

## Prerequisites
* HTML
  * https://www.tutorialspoint.com/html/
* Fundamental Understanding of Web Scraping
  * https://en.wikipedia.org/wiki/Web_scraping
* Know how to do basic webscraping
  * Python3 + BeautifulSoup4
  * http://www.pythonforbeginners.com/beautifulsoup/beautifulsoup-4-python
  * Java + Juant(?) 
  * http://jaunt-api.com/ 
…

## Features

* The extension allows you to perform webscraping without any programming knowledge whatsoever.
* You simply define HOW the information is obtained and what you’re calling it and Charlotte will do the rest.
* After scraping any page on the internet you can create a module that shows you the data you’ve scraped.
* The page is just an HTML file with the Charlotte webcrawler API built into it fetching the information
* There are 3 types of modules (selectable from the Chrome omnibar button):
1. Generic - Displays information fetched once it’s open
1. Notification - Periodically checks if information on a page has changed and then displays a message
1. Feed - ?
These modules are easily sharable.
For developers: Export your webscraping code to one of several languages including Python, Java, and C. 



## Examples
Examples
Searching for/getting the rating of a movie on imdb
Get the 
Why Open Source? (https://opensource.org/faq) 
Can the entire project can be completed in the public eye?
Webscraping and webcrawling isn’t illegal. Using a webscraper for commercial means might be sketchy, especially if a site offers a public API.
Is there already an open source alternative actively being worked on?
Python: https://scrapy.org/
Web extension(?) https://scrapinghub.com/portia/ 
 Is there a relevant problem solved by this project?
Where to Next?
Machine learning/Artificial Intelligence? 
Could Charlotte be used for things such as NLP/OCR?

Practice Problems
Pick whatever language and library you think works best for you and see if you can accomplish any or all of these. 
Get a list of all the pages on a website by following unique “a” tags
Get the top 10 comments from the top 10 posts on Reddit
(Probably hard) Given any page on wikipedia, see if you can get to Hitler (https://en.wikipedia.org/wiki/Adolf_Hitler) in less than

Troubleshooting:
AJAX Requests/Dynamic Webpages are hard to predict
Charlotte could have the ability to ‘scroll’ and ‘wait’ for webpages to load

Charlotte would have two parts:

A [Chrome] browser extension
Allows user to specify some settings
Set up fields (key-value pairs) to be returned by Charlotte
Exports the code as a file (or as a copy/paste)
Has an if-then architecture (maybe commands similar to SQL?)
Select XXX if YYY else ZZZ then ….
A number of libraries written in various languages (JS, Python, C, Java)
Share mostly the same API
Charlotte is essentially a simple virtual browser (not complex)
Performs a series of steps (operations)  in order to scrape information
First Open Page
Each 

Suggested team composition
	1 person works on Chrome extension backend
	1 person works on Chrome extension frontend (design and what not)
	1 person works on JS Library
	1 person works on Python Library
	1 person uses the information accumulated here to write a coherent documentation

API (all namespaced to Charlotte):

There are two main classes to Charlotte. A mother spider and a large number of tiny little Charlotte babies. The mother spider spins the web while the baby spiders walk on it, all the while they send useful information back via the vibrations on the web. I actually have no idea what I’m talking about (yet) so ignore this part and anything after it.

The API is inspired by If-This-Then-That 

Whenever you navigate to a new URL, Charlotte sends a baby spider there and that baby spider communicates information back to Charlotte.

This is probably a good idea to implement because:
It’s asynchronous (things take time)
It allows you to chain methods and overwrite the prototypes
 
Ex:
Charlotte.from(“google.com”).bring( { data_item : location … } ).if ( [ conditions ] )

