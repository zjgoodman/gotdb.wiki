# Tests
## Testing the model
#### Part 1
Our unit tests for the models in phase1 are very basic.  Since there is no database yet, they simply create an instance of each model with given parameters and then use the instance's variables to access its data members and compare to the expected values. Eventually these tests will prove our models are interacting with the database as expected. Creating a model instance won't just simply assign the parameters to its data members. Instead, it will store these values inside the database.  Then, we can use the model's get_member_data() methods to access the database and prove that data was stored correctly.

######Example of Model Test:
``````
	def test_person_1(self):
        """
        Testing Person Models
        Create and store Person model
        check for correct output.
        """
        person = models.Person(first_name='Eddard',
                               last_name='Stark',
                               titles='Lord of Winterfell',
                               status='Dead',
                               bio='Neds bio')
        first_name = person.first_name
        last_name = person.last_name
        titles = person.titles
        status = person.status
        bio = person.bio

        self.assertEqual(first_name, 'Eddard')
        self.assertEqual(last_name,  'Stark')
        self.assertEqual(titles,     'Lord of Winterfell')
        self.assertEqual(status, 	 'Dead')
        self.assertEqual(bio,        'Neds bio')
``````
_Similar for all models this is a People test, attempts to get each of the attributes and then asserts that they are equal to expected results._

####Part 2
We implemented our tests very similarly to part 1. We simply create a instance of a class (model) and test the values to make sure everything is being stored correctly. The main difference are the checks on our foreign keys. We needed to make sure that these were linking correctly so we are created instances of these classes as well and linking them accordingly. 

######Example of Model Test:
``````
def setUp(self):
 self.region = Region.objects.create(name="it has castles",
                                     capital_name=Castle.objects.create(name='whatever'),
                                     ruling_house=House.objects.create(name='that one house'),
                                     description='may the lord bless your soul')


def test_region_names_1(self):
        """
        Testing region Models
        Create and store Region model
        check for correct output.
        """
        self.assertEqual(self.region.__str__(), 'it has castles')
        self.assertEqual(self.region.capital_name.__str__(), 'whatever')
        self.assertEqual(self.region.ruling_house.__str__(), 'that one house')
        self.assertEqual(self.region.description, 'may the lord bless your soul')
``````
We use the method setup() to store variables that will be used by all test so that each test gets a fresh instance each time. We then call each test such as the one above and compare their output with what is expected. 

## Testing the API

#### Part 1
Another test that will be fully implemented in phase two is confirming our api is working as intended. The format for this type of testing is to create a GET request to a specific page on our site and compare the response object with an expected json object's vtrying new makefilealues. In doing this we confirm our api is accurate and working as intended.

######Example of API Test:
``````
def test_api_get_person (self):
        """
        Doing an http get on people.
        Expecting a response with a json object
        containing a collection each persons data members
        """
        response = requests.get(self.url + '/content/api/people/')
        self.assertEqual(response.status_code, 200)
        actual = response.json()  # convert response to json obj
        expected = [{"id":2,"first_name":"Robert","last_name":"Baratheon","status":"Dead","bio":"He loves women"},{"id":3,"first_name":"Tywin","last_name":"Lannister","status":"Dead","bio":"Tywin is (was) pretty scary"},{"id":1,"first_name":"Ned","last_name":"Stark","status":"Dead","bio":"Ned is cool"}]
        self.assertEqual(actual, expected)
``````
_Again showing the person version of the test, this requests a url with a certain subject name appended, then confirms that the returned attributes equal the expected._

#### Part 2
REST API testing is fully updated with tests for each section of the API (People, regions, castles, houses). We simply request a response from the api url and analyze the data that was returned. We use a GET command to receive the data and load it into json. We then check that the returned response is 200 and that the data matches our expected values. 

######Example of API Test:
``````
 def test_api_get_person (self):
        """
        Doing an http get on people.
        Expecting a response with a json object
        containing a collection of each persons data members
        """
        response = requests.get(self.url + '/content/api/people/eddard_stark')
        self.assertEqual(response.status_code, 200)
        actual = response.json()  # convert response to json obj

        #check response
        self.assertEqual("Eddard", actual['first_name'])
        self.assertEqual("Stark", actual['last_name'])
        self.assertEqual("Deceased", actual['status'])
``````
This the the test for getting a specific person named Eddard Stark. 

## Part 1 Test Results

Results after running 'make unittest'

``````
nosetests proj3site/populate_content --with-coverage --cover-package=populate_content --verbosity=1
Creating test database for alias 'default'...
...............
Name                          Stmts   Miss  Cover   Missing
-----------------------------------------------------------
populate_content                  0      0   100%   
populate_content.migrations       0      0   100%   trying new makefile
populate_content.models          62      1    98%   139
-----------------------------------------------------------
TOTAL                            62      1    98%   
----------------------------------------------------------------------
Ran 15 tests in 0.291s

OK
Destroying test database for alias 'default'...
``````

## Part 2 Test Results
In part two we have removed nosetest and opted to use standard coverage. Coverage runs along side our test case run and takes notes of what lines ran. It then reports back with a percentage of lines ran and which lines were not tested. Coverage tries to report back on all files used during the testing process. We wanted to discourage this as many of these files were created automatically by Django. In order to do this we need to use the --source <file> arguments. Coverage will only track and report information on these listed files. This allows us to only get a report on models.py. Results after running 'make unittest': 
``````
coverage3 run --source proj3site/populate_content/models.py --branch proj3site/manage.py test proj3site/populate_content

Creating test database for alias 'default'...

..
----------------------------------------------------------------------
Ran 6 tests in 5.858s

OK
Destroying test database for alias 'default'...
coverage3 report -m
Name                                Stmts   Miss Branch BrMiss  Cover   Missing
-------------------------------------------------------------------------------
proj3site/populate_content/models      68      2      2      1    96%   43, 183
