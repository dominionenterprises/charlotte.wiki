Welcome to the blessed-charlotte wiki!

https://docs.google.com/document/d/1N4LGDlacGs5woCnKOIP5JWf_a4y2dCdrjfjuvnkeSAE/edit#heading=h.5rnckk8hx7yp

Charlotte Webcrawler

Our Charlotte Webcrawler is a program made not just with programmers in mind, but also those who want an easy way to automate their internet experience. Charlotte has eight  More specifically, it’s a great open source and multipurpose tool.
Ideally, Charlotte will be small and have only a few, but massively useful features.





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

