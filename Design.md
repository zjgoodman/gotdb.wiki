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

Additionally, due to the specific nature of a page when scraping data for the larger phase 2 of the website, the scraping code has become quite large with many specific checks for pages of different types. Once a specific type (e.g. region, person, place) has been parsed once though, most other pages of that type follow the same or a very close model. Instead of converting the data to json which would have caused some errors with nulls, odd parsing, and other issues, the soup was modified to print into a very readable json-style .txt format. This made finding any errors easy before saving the output as the desired json for use in the database.

**More Information on Beautiful Soup:**

* [Beautiful Soup documentation](http://www.crummy.com/software/BeautifulSoup/bs4/doc/)

* [A simple Beautiful Soup tutorial](http://zevross.com/blog/2014/05/16/using-the-python-library-beautifulsoup-to-extract-data-from-a-webpage-applied-to-world-cup-rankings/)
***


##Database Models
_The database is split into 3 main models: People, Castles, Regions. A 4th model, Houses, acts as a sort of wrapper for People and helps build connections with other models. With our scraper, each attribute of a model contains a title with ':' followed by the attribute value.

### People:
######Attributes:
* person_id: unique identifier for each person

* first_name: First name of the character

* last_name: Last name of the character

* houses: houses the character belongs to

* loyal_to: houses the character is loyal to

* actor: Person who plays the character in the TV show

* titles: A list of titles the character had

* region_from: Home of the character, might be a castle

* status: Are they dead or alive

* bio: Biography of the character based primarily on the show

People encompasses both major and minor characters in the GoT universe. The House attribute will link to the House page. Home will link to the castle page if there is one. Info for people pulled from [Westeros.org](www.westeros.org).

### Houses:
###### Attributes:
* house_id: unique identifier for house

* name: name of the house

* words: Saying(s) the house is known for

* sigil: description of house sigil

* castles_controlled: currently controlled castles

* description: description of the house

* members: characters that belong to the house

Houses are a major part of the Game of Thrones universe and help to see where allegiances lie. This was included to allow easier grouping of the People model, as well as allow for more connections to be drawn between the People model and others.

### Castles:
###### Attributes:
* castle_id: unique identifier for each place/city/castle

* name: Name of the castle

* region_name: Which region the castle is located in

* primary_house/previous_houses: Past and present families that ruled over the castle/city

* description: A description of the castle and possibly a more detailed location (varies)

* history: A history of relevant events that have taken place at the castle

Castles encompasses all landmark castles/cities that people included hail from. The location attribute will link to our region model. Ruling family will link to the House page related to that family. Info for castles pulled from [Game of Thrones Wiki](http://gameofthrones.wikia.com/wiki/).

### Regions:
###### Attributes:
* region_id: unique identifier for each region

* other_castles: other cities/places aside from the capital

* resident_houses: houses found in the region that do not rule

* name: Name of the region

* capitol_name: Capitol city of the region

* ruling_house/previous_ruling_houses: Past and present families that ruled over the region.

* description: A description of the region

* history: A history of relevant events that have taken place in that region

Regions encompasses all regions where a major or minor character may hail from. The capitol attribute will link to the related castle page. Ruling family will link to the House page related to that family. Info for regions pulled from [Game of Thrones Wiki](http://gameofthrones.wikia.com/wiki/).
***

## RESTful API with Django REST framework

Our goal was to turn the information found in our database into callable JSON through simple GET commands. We did this by implementing Djangos' REST framework. The first step was to create a serialize class for each model. This basically tells our API what information to pull from the model and package up. for example, in the person model we are pulling attributes such as first name, last name, status, and bio which gets packaged up for later use in converting to JSON. 

    class PeopleSerializer(serializers.ModelSerializer):
        class Meta:
            model = Person
            fields = ('id', 'first_name', 'last_name', 'status', 'bio')

The class that does the JSON parsing is in the view.py file. It is called JSONResponse. It takes in a serialized data packet and formats it accordingly.

    class JSONResponse(HttpResponse):
        def __init__(self, data, **kwargs):
            content = JSONRenderer().render(data)
            kwargs['content_type'] = 'application/json'
            super(JSONResponse, self).__init__(content, **kwargs)

On the user side we have created special views for the api similar to our regular views for accessing our web pages. The views simply take in a GET request, looks up the requested data in our database, and serializes it using our serialize classes. We can then send this serialized data into our JSON parser and return it to the user. 

    def person_api_list(request):
        if request.method == 'GET':
             people = Person.objects.all()
             serializer = PeopleSerializer(people, many=True)
             return JSONResponse(serializer.data)

The last step was to set up the url paths to these views. GET command:

    /content/api/section/detail

Where section is people, castles, or regions and detail is a single item in that section.

So for example if I wanted to pull up information for Ned Stark I would simply send a GET request to:

    /content/api/people/Ned_Stark

This would return: {"id":1,"first_name":"Ned","last_name":"Stark","status":"Dead","bio":"Ned is cool"}

#####See [Apiary Documentation](http://docs.gotapi.apiary.io/#) for more information
-------------------------------------------------------------------------------------

##Front End with Bootstrap

Bootstrap provides a modular set of HTML documents, CSS stylesheets, and simple front-end JavaScript meant to serve as building blocks for sophisticated website design and layout. The layout and aesthetic design of our site is built entirely from Bootstrap templates, including both those provided by the Bootstrap developers and those offered for free by online communities; this provided us with a useful framework for HTML templates into which we could embed our scraped content.

In part two, we continued to build CSS and HTML on top of the basic framework built with Bootstrap in part one, utilizing greater customization of the stylesheets and HTML documents as we became more familiar with their structure and syntax. We added images and customized the layout to be clean, logical, and readable, focusing on using pictures and visual blocks to keep navigation simple and easy-to-follow.

-------------------------------------------------------------------------------------

##Back End with Django

The bulk of the work happening under the hood for our site relies on Django, a Python web framework that provides the necessary tools for embedding dynamic content into HTML templates. This allowed us to re-use single HTML documents for multiple web pages by fetching whatever content we wished to display and generating valid HTML for it on-the-fly. Django (for the time being) fetches content from a very simple SQLite database; this content is in turn represented as the data members of a particular type of Python class that Django defines which represent our chosen models. Instances of these classes represent instances of our models--a Person, a Castle, or a Region--and capture the data we wish to use. We defined a Django app called populate_content, which handles HTTP requests that require (a) dynamically-generated URLs and (b) dynamic embedding of content into an HTML template based on the nature of the request (what link the user clicked on, what section of the site they were on--essentially, what data they were hoping to see).

In part 2, the models implemented in Django served as the framework for our MySQL database and the logical relations therein: a Person connects to the House or Houses they are part of and vice versa, a Region connects to several Castles, and each Castle points back to a single Region, and so on. These relationships are defined as Fields within each Django model. For the Castle to Region relation, for instance, we have

```
region_name     = models.ForeignKey(Region, null=True)
```

which defines a one-to-one relationship. For the reverse (Region to Castle), we have

```
capital_name  = models.ForeignKey('Castle', null=True)
other_castles = models.ManyToManyField('Castle', blank=True, related_name='castles_in_region')
```

which defines both a one-to-one (each Region has a single capital) and one-to-many (most Regions have more than one Castle) relationship. Models also contain simpler Fields (TextFields and CharFields, mostly) that contain basic datatypes associated with the model (a name, or a description, for instance). As an example,

```
region_id  = models.CharField(max_length=200, null=True)
name       = models.CharField(max_length=200, null=True)
```

defines a unique identifier for a region (region_id) and a more human-readable name (name).

Each model is translated by Django into a set of empty database tables whose columns correspond to individual fields and whose rows represent individual instances of that model. Once these tables were migrated into our MySQL server on Rackspace, we were able to execute SQL commands to define individual People, Regions, Castles, and Houses, along with the myriad connections between them, and then run SQL queries to generate sets satisfying particular requirements. Each House page, for example, has a table of People belonging to that House. This table was created by querying the database for People whose "loyal_to" field equaled that particular House, then storing those People in the House models' "members" field.

From here, Django handles HTTP requests for a House page in views.py by assembling a context--essentially, a Python dictionary--that (following the same example) associates the key 'people' with an iterable across all of the People we looked up with our MySQL query, along with various other attributes we will want to display as part of our HTML page:

```
context = {'house'      : house, 
           'people'     : house.members.all(), 
           'description': format_html_join('\n', '<p>{0}</p>', ((force_text(p),) for p in re.split("<p>|</p>", house.description))),
           'castles'    : house.castles_controlled.all(),}
```

Along with an HTML template, "context" is passed as an argument to the Django 'render' function, which assembles a functional HTML document by filling in template tags and filters in our HTML template with the values defined in our context. For example,

```
{% if people %}      
  <ul>
    {% for person in people %}
      <li><a href="/content/people/{{ person.person_id }}/">{{ person }}</a></li>       
    {% endfor %}
  </ul>
{% else %}
    <p>No people are available.</p>
{% endif %}
```

first uses an if-statement (enclosed in {% ... %}) to check if there are any people in 'people' (which Django replaces with the iterable we defined as a value in the context we sent to render); if there are, the template iterates through the list and outputs the HTML we specify--here, a list-item with a link to the person's page, displayed to the user as the person's name. This simple technique allows for the creation of dynamic sites encompassing potentially vast amounts of data with only a handful of HTML documents. 

--------------------------------------------------------------------------------------