# Design & Tools

***

## Data Scraping with Beautiful Soup
Surprisingly, with a topic as popular as Game of Thrones, there were no easy to find databases relevant to the information we wished to collect. Thus, the next best resource for us was wikis. Unfortunately, pulling information off a wiki is much more difficult than from a table or database as there are many dividers, images, and links to avoid when attempting to pull useful data. Beautiful Soup is a great resource to help overcome these challenges.
Below is the code used to pull descriptions from various Game of Thrones Wikia pages (coded in Python):
`````print("\nPlaces:\n")`````
`````regions = False`````
`````houses = False`````
`````for place in ('Winterfell', 'Storm\'s_End', 'Casterly_Rock', 'The_North', 'The_Stormlands', 'The_Westerlands', 'House_Stark', 'House_Baratheon', 'House_Lannister'):`````
	`````#place = 'Winterfell'`````
	`````if place == 'The_North':`````
		`````print("\nRegions:\n")`````
		`````regions = True`````
	`````if place == 'House_Stark':`````
		`````print("\nHouses:\n")`````
		`````houses = True`````
	`````site = 'http://gameofthrones.wikia.com/wiki/' + place`````
	`````page = urllib2.urlopen(site)`````
	`````soup = BeautifulSoup(page)`````
	`````print(place + ':')`````
	`````data = soup.find('div', id = "mw-content-text")`````
	`````for parag in data.find_all('p'):`````
		`````parag = str(parag)`````
		`````#Parse out any '<' or '>' and inbetween to remove ugly html`````
		`````while parag.find('<') != -1 and parag.find('>') != -1:`````
			`````start = parag.find('<')`````
			`````cut = start`````
			`````end = parag.find('>')`````

			`````while (start < end):`````
				`````start += 1`````
				`````if parag[start] == '<':`````
					`````cut = start`````
			`````parag = parag[:cut] + parag[end + 1:] #removed bracketed section`````
		`````#Parse out any brackets and references inbetween`````
		`````while parag.find('[') != -1 and parag.find(']') != -1:`````
			`````start = parag.find('[')`````
			`````cut = start`````
			`````end = parag.find(']')`````

			`````while (start < end):`````
				`````start += 1`````
				`````if parag[start] == '[':`````
					`````cut = start`````
			`````parag = parag[:cut] + parag[end + 1:] #removed bracketed section`````
		`````print(parag)`````
	`````print('\n\n')`````