# Tests
## Testing the model
Our unit tests for the models in phase1 are very basic.  Since there is no database yet, they simply create an instance of each model with given paramaters and then use the instance's methods to access its data members and compare to the expected values. Eventually these tests will prove our models are interacting with the database as expected. Creating a model instance won't just simply assign the paramaters to its data members. Instead, it will store these values inside the database.  Then, we can use the model's get_member_data() methods to access the database and prove that data was stored correctly.

######Example of Model Test:
``````
	# Person(first_name, last_name, titles, status, bio)
	def test_person_1 (self):
		person 		= models.Person('Eddard',
			'Stark',
			'Lord of Winterfell',
			'Dead',
			'Neds bio')
		first_name 	= person.get_first_name()
		last_name 	= person.get_last_name()
		titles 		= person.get_titles()
		status 		= person.get_status()
		bio 		= person.get_bio()
		string      = person.__string__()

		self.assertEqual(first_name, 'Eddard')
		self.assertEqual(last_name,  'Stark')
		self.assertEqual(titles,     'Lord of Winterfell')
		self.assertEqual(status, 	 'Dead')
		self.assertEqual(bio,        'Neds bio')
		self.assertEqual(string, 	 'Eddard Stark')
``````
_Similar for all models this is a People test, attempts to get each of the attributes and then asserts that they are equal to expected results._


## Testing the api
Another test that will be fully imlemented in phase two is confirming our api is working as intended. The format for this type of testing is to create a GET request to a specific page on our site and compare the response object with an expected json object's values. In doing this we confirm our api is accurate and working as intended.

######Example of API Test:
``````
def test_api_get_person (self):
		"""
		Doing an http get on person 'Ned Stark'. 
		Expecting a response with a json object
		containing Ned Starks data members
		"""
		response = requests.get(self.url + 'people/Ned_Stark')
		self.assertEqual(response.status_code, 200)
		actual = response.json() #convert response to json obj
		expected = [{'Name':'Ned Stark', 
			'Title':'King of the North',
			'Status':'Dead',
			'Bio':'Neds bio',}]
		self.assertEqual(actual, expected)
``````
_Again showing the person version of the test, this requests a url with a certain persons name appending, then confirms that the returned attributes equal the expected._