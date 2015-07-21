We were tasked with implementing GoToPaws' API into our website. We decided to do this through the inclusion of a separate pets section of our website. The url is simply housedowning.me/all_pets/. In order to implement this we needed to gain access to their API which is in JSON form. We used the same technique that we used for pulling in the caches during the Netflix project. We imported the urlopen and json packages so that we can make a get request and format the returned data. Below is the code used to import the pet data.
``` 
url = urlopen("http://gotopaws.me/api/pets/")
pets = json.loads(url.read().decode(url.info().get_param('charset') or 'utf-8'))
```
Once we had all of the data stored as JSON files we needed to create models for the data. GoToPaws has three sections Pets, Shelters, and Cities. We created a model for each of these sections and included the fields found in their API documentation. We then made a migration to take note of the model changes. after this we loaded the json files into our database using python3 proj3site/manage.py loaddata pets.json. We could now get all of their information and load it into a webpage.

####UPDATE WITH HOW OUR WEBPAGE WORKS FOR THIS SECTION.