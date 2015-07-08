# Tests
## Testing the model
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


## Testing the API
Another test that will be fully implemented in phase two is confirming our api is working as intended. The format for this type of testing is to create a GET request to a specific page on our site and compare the response object with an expected json object's vtrying new makefilealues. In doing this we confirm our api is accurate and working as intended.
nosetests proj3site/populate_content --with-coverage --cover-package=populate_content --verbosity=1
Creating test database for alias 'default'...
...............
Name                          Stmts   Miss  Cover   Missing
-----------------------------------------------------------
populate_content                  0      0   100%   
populate_content.migrations       0      0   100%   
populate_content.models          62      1    98%   139
-----------------------------------------------------------
TOTAL                            62      1    98%   
----------------------------------------------------------------------
Ran 15 tests in 0.291s

OK
Destroying test database for alias 'default'...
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