Concepts:

## Getting data
* visit http://api.nbp.pl/api/exchangerates/rates/c/usd/last/10/?format=json 
* see what data you get from this address (you may want to install jsonview extension for your browser)
* use `requests` module to grab this data using python:

````py
import requests
response = requests.get('http://api.nbp.pl/api/exchangerates/rates/c/usd/last/10/?format=json')
print(response.text)
````

* you can transform this data to python object using json.parse (this is called deserialization) 
````py
import json
responseDict = json.loads(response.text)
print(responseDict['currency']) # now it's a python dictionary
````

