# Design & Tools

## Data Scraping with Beautiful Soup
Surprisingly, with a topic as popular as Game of Thrones, there were no easy to find databases relevant to the information we wished to collect. Thus, the next best resource for us was wikis. Unfortunately, pulling information off a wiki is much more difficult than from a table or database as there are many dividers, images, and links to avoid when attempting to pull useful data. Beautiful Soup is a great resource to help overcome these challenges.
Below is the code used to pull descriptions from various Game of Thrones Wikia pages (coded in Python):
```
for place in ('Winterfell', 'Storm\'s_End', 'Casterly_Rock', 'The_North', 'The_Stormlands', 'The_Westerlands', 'House_Stark', 'House_Baratheon', 'House_Lannister'):
	#place = 'Winterfell'
	site = 'http://gameofthrones.wikia.com/wiki/' + place
	page = urllib2.urlopen(site)
	soup = BeautifulSoup(page)
	print(place + ':')
	data = soup.find('div', id = "mw-content-text")
	for parag in data.find_all('p'):
		parag = str(parag)
		#Parse out any '<' or '>' and inbetween to remove ugly html
		while parag.find('<') != -1 and parag.find('>') != -1:
			start = parag.find('<')
			cut = start
			end = parag.find('>')

			while (start < end):
				start += 1
				if parag[start] == '<':
					cut = start
			parag = parag[:cut] + parag[end + 1:] #removed bracketed section
		#Parse out any brackets and references inbetween
		while parag.find('[') != -1 and parag.find(']') != -1:
			start = parag.find('[')
			cut = start
			end = parag.find(']')

			while (start < end):
				start += 1
				if parag[start] == '[':
					cut = start
			parag = parag[:cut] + parag[end + 1:] #removed bracketed section
		print(parag)
	print('\n\n')
```
The loop goes through each place we wish to search, formatted as the wiki URLs have them. After appending the place we wish to search to the base website name, it opens the html for that page using the urllib2's urlopen method, the only method from urllib2 used. Now Beautiful Soup takes over:

######def BeautifulSoup(page):
_Constructs a BeautifulSoup object using the html document page, BeautifulSoup is capable of taking many different kinds of pages/documents but for our purpose just html was used._

---------------------------------------------------------------------------------------------------------

Next Beautiful Soup's binary find method is used to find the location of the description text (most find method calls will need to be page specific):

######def BeautifulSoup.find(tar, **attributes):
_Returns the text located within a tar (like 'div') that has all of the passed attributes (attributes are passed in dictionary format, as seen with id = "mw-content-text" in above code snippet), if there are multiple places that fit what you wish to find, the first will be returned. If no attributes are passed, the first line of the html doc that matches tar will be returned._

---------------------------------------------------------------------------------------------------------

Now that we have found our desired location (where the description text is) we would like to pull all of the paragraphs from this section. This is where Beautiful Soup's find all methods comes in handy:

######def BeautifulSoup.find_all(tar, **attributes):
_Extremely similar to the find method listed above, however find_all creates a generator with all instances that match the given tar and attributes instead of returning only the first match_

---------------------------------------------------------------------------------------------------------

With all needed data collected, we are left with clean-up. Many of the paragraphs pulled with find_all are riddled with brackets that were used for html coding and make the raw data very unpleasant. To fix this, the raw data was cast to a string and any brackets along with the text inside of it were removed using the two while-loops posted in the above code.

Although the initial set-up of this code took a while and may seem like overkill, any future places we wish to look up can now be appended to the list without any other modification to the code needed.

**More Information on Beautiful Soup:**

* [Beautiful Soup documentation](http://www.crummy.com/software/BeautifulSoup/bs4/doc/)

* [A simple Beautiful Soup tutorial](http://zevross.com/blog/2014/05/16/using-the-python-library-beautifulsoup-to-extract-data-from-a-webpage-applied-to-world-cup-rankings/)
***


##Database Models
_The database is split into 3 main models: People, Castles, Regions. With our scraper, each attribute of a person contains a title with ':' followed by the attribute value._

### People:
######Attributes:
* First Name: First name of the character

* Last Name: Last name of the character

* Actor: Person who plays the character in the TV show

* Titles: A list of titles the character had

* Home: Home of the character, might be a castle

* Status: Are they dead or alive

* Bio: Biography of the character based primarily on the show

People encompasses both major and minor characters in the GoT universe. The House attribute will link to the House page. Home will link to the castle page if there is one. Info for people pulled from [Westeros.org](www.westeros.org).


### Castles:
###### Attributes:
* Name: Name of the castle

* Location: Which region the castle is located in

* Ruling Family: Past and present families that ruled over the castle/city

* Description: A description of the castle and possibly a more detailed location (varies)

* History: A history of relevant events that have taken place at the castle

Castles encompasses all landmark castles/cities that people included hail from. The location attribute will link to our region model. Ruling family will link to the House page related to that family. Info for castles pulled from [Game of Thrones Wiki](http://gameofthrones.wikia.com/wiki/).

### Regions:
###### Attributes:
* Name: Name of the region

* Capitol: Capitol city of the region

* Ruling Family: Past and present families that ruled over the region.

* Description: A description of the region

* History: A history of relevant events that have taken place in that region

Regions encompasses all regions where a major or minor character may hail from. The capitol attribute will link to the related castle page. Ruling family will link to the House page related to that family. Info for regions pulled from [Game of Thrones Wiki](http://gameofthrones.wikia.com/wiki/).

### API with Django REST framework

Our goal was to turn the information found in the database into callable JSON through simple GET commands. We did this by implementing Djangos' REST framework. The first step was to create a serialize classes for each model. This basically tells our api what information to pull from the model and package up. for example, in the person model we are pull attributes such as first name, last name, status, and bio which gets packaged up for later use in converting to JSON. 
'''
class PeopleSerializer(serializers.ModelSerializer):
    class Meta:
        model = Person
        fields = ('id', 'first_name', 'last_name', 'status', 'bio')
'''
The class that does the JSON parsing is in the view.py file. It is called JSONResponse. It automatically takes in a serialized data packet and formats it accordingly.
'''
class JSONResponse(HttpResponse):
    """
    An HttpResponse that renders its content into JSON.
    """
    def __init__(self, data, **kwargs):
        content = JSONRenderer().render(data)
        kwargs['content_type'] = 'application/json'
        super(JSONResponse, self).__init__(content, **kwargs)
'''
On the user side we have created special views for the api similar to our regular views for accessing our web pages. The views simply take in a GET request, looks up the requested data in the database, and serializes it using our serialize classes. We can then send this serialized data into our JSON parser and return it to the user. 
'''
def person_api_list(request):
    """
    List all code snippets, or create a new snippet.
    """
    if request.method == 'GET':
        people = Person.objects.all()
        serializer = PeopleSerializer(people, many=True)
        return JSONResponse(serializer.data)
'''
The last step was to set up the url paths to get to these views. GET commands to:  /content/api/section/detail
where section is people, castles, regions and detail is a single item in that section.
So for example if I wanted to pull up information for Ned Stark I would simply send a GET request to:
/content/api/people/Ned_Stark/
This would return: 
{"id":1,"first_name":"Ned","last_name":"Stark","status":"Dead","bio":"Ned is cool"}

# Tests
## Testing the model
Our unit tests for the models in phase1 are very basic.  Since there is no database yet, they simply create an instance of each model with given paramaters and then use the instance's methods to access its data members and compare to the expected values. Eventually these tests will prove our models are interacting with the database as expected. Creating a model instance won't just simply assign the paramaters to its data members. Instead, it will store these values inside the database.  Then, we can use the model's get_member_data() methods to access the database and prove that data was stored correctly. 

## Testing the api
Another test that will be fully imlemented in phase two is confirming our api is working as intended. The format for this type of testing is to create a GET request to a specific page on our site and compare the response object with an expected json object's values. In doing this we confirm our api is accurate and working as intended. 