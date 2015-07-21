We were tasked with implementing GoToPaws' API into our website. We decided to do this through the inclusion of a separate pets section of our website. The url is simply [housedowning.me/gotopaws/](housedowning.me/gotopaws/), or you can navigate to the page through our About page (link at the bottom). In order to implement this we needed to gain access to their API which is in JSON form. We used the same technique that we used for pulling in the caches during the Netflix project. We imported the urlopen and json packages so that we can make a get request and format the returned data. Below is the code used to import the pet data.
``` 
url = urlopen("http://gotopaws.me/api/pets/")
pets = json.loads(url.read().decode(url.info().get_param('charset') or 'utf-8'))
```

Once we had all of the data stored as JSON files we needed to create models for the data. GoToPaws has three sections Pets, Shelters, and Cities. We created a model for each of these sections and included the fields found in their API documentation. We then made a migration to take note of the model changes. After this we loaded the json files into our database using python3 proj3site/manage.py loaddata pets.json. We can now load all of the data into a webpage.

-------

For our webpage, we chose to focus on the pet model, as this contained most of the valuable information. We focused on 5 attributes:  pic_url, pet_name, pet_city(_url), pet_shelter(_url), and pet_breed. As there was no text descriptions of the animals in the json, we wanted to keep it to short/simple links and a picture that led to their (GoToPaws group) page which is more flushed out with some static descriptions. There are currently only 3 pets to work with so the list for the page is a little lacking, but any future additions to the GoToPaws API would just require a refresh of our json to pull any new pets and their related info. 