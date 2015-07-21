#Search
##What Tools Did We Need?
Having a search functino is a topic of ever increasing importance.  That is why for part 3 of building our website, the main goal was to add a search capability to our database.  In order to accomplish this we decided to use the tools Haystack and Whoosh. 

Haystack provides a modular search for Django. What this means is that Haystack is an abstraction layer above the actual search engine (Whoosh in our case) and allows us as the developers to change search backends without having to modify our code. This flexibility is a very nice feature because as inexperienced developers, writing code that is portable and flexible between different search backends would allow us to change from Whoosh if our needs changed. The power of Haystack is in its ability to map Django models in a way the search index understands by easily specifying which fields in a model should be indexed and also how that field should be indexed. 

Whoosh is an open source, pure Python search engine. Because it is pure Python, it was easy to integrate into our project. Whoosh lets us index free-form or structured text and then quickly find matches based on some search criteria. 

##How Did We Use These Tools?
To actually implement these tools and create a search function, we made a new dedicated search page. This page is where the user is redirected to after using the search bar on any of our pages.  The goal was to have the results displayed in a clean and concise manner and have everything clickable so the user can find what they are looking for.  In order to get this page to display any actual results, we had to use Haystack to create indexes for each of our models. An example search index looks like: 
```
class PersonIndex(indexes.SearchIndex, indexes.Indexable):
    text = indexes.CharField(document=True, use_template=True)
    def get_model(self):
        return Person
    def index_queryset(self, using=None):
         return self.get_model()._default_manager.all()
```
What this code essentially does is gather all of our Person objects and create a set of them that is indexable and searchable through Haystacks api. From here we can create indexes for each of our Person objects. Once we have those we have to tell Haystack which fields are we want to be able include in our search.  For example, if we just used a Person's name field to search by, then we would not have many results. If instead, we use that same Person object and also return the castles they control and what house they are in etc, then we fill out the search results much better. Way more is returned by increasing the number of Person object fields that are indexed. For example, our Person object index looks like:

```
{{ object.first_name }}
{{ object.last_name }}
{{ object.houses }}
{{ object.titles }}
{{ object.castles_controlled }}
{{ object.status }}
{{ object.actor }}
{{ object.bio }}
```
As you can imagine, by using many fields in all our models, our search results becomes very robust and include a lot of interactions between the models which is desirable. 

