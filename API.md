# API

In part 2 (project #4) we implemented our api.  Several steps were involved in making this possible. First and foremost we had to update our apiary documentation to reflect the design choices we wanted our api to be able to handle. For this project that included adding an additional model "houses" to the existing documentation.  The new house model will interact with our other models in many to many relationships. This design choice was made to make our webpages more readable and more easily searched.  Also, the house page will serve as another easy way to group our other models for searching and organizing.  Our new house model looks like:

House models correspond to families that own castles.
A House has the following attributes that appear on its page:
- Name
- Words
- Location (ForeignKey Region)
- Castle Name (ForeignKey Castle)
- Description
- People (ForeignKey Person)

To implement our api we used the djangorestframework.  This tool required us to create a serializer class for each model type.  For example: 
```
class PeopleSerializer(serializers.ModelSerializer):
    class Meta:
        model = Person
```
The serializer's purpose is to serialize/deserialize instances of that model type. By doing this we can turn these model instances into usable representations such as json.  A nice feature of the djangorestframework is that if you do not hard code the fields a serializer is looking for, then it will simply pull the fields from the model itself. This is a nice feature because now updating the model to add a field or change a field name for more clarification doesn't require you to fix the serializer.  

The next step was to create a view for each api call that invokes the serialzer on a specific instance or all instances of a model type. For example listing all the people in our database at /content/api/people/ was accomplished with this view:
```
def person_api_list(request):
    """
    List all people (characters).
    """
    if request.method == 'GET':
        people = Person.objects.all()
        serializer = PeopleSerializer(people, many=True)
        return JSONResponse(serializer.data)
```
And just like that it is possible to query the database for all person objects and present it an a pleasent json view. As of this writing near the end of part 2 (project #4), we have the following api calls implemented:

- /content/api/people/ -> returns all people in json format
- /content/api/castles/ -> returns all castles in json format
- /content/api/regions/ -> returns all regions in json format
- /content/api/houses/ -> returns all houses in json format
- /content/api/people/{person} -> returns a single person and its attributes in json format
- /content/api/castles/{castle} -> returns a single castle and its attributes in json format
- /content/api/regions/{region} -> returns a single region and its attributes in json format
- /content/api/houses/{house} -> returns a single house and its attributes in json format