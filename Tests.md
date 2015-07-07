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
## Testing the api
Another test that will be fully imlemented in phase two is confirming our api is working as intended. The format for this type of testing is to create a GET request to a specific page on our site and compare the response object with an expected json object's values. In doing this we confirm our api is accurate and working as intended. 