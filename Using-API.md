# API crash course

## Getting data
* visit http://api.nbp.pl/api/exchangerates/rates/c/usd/last/10/?format=json 
* see what data you get from this address (you may want to install jsonview extension for your browser)
* use `requests` module to grab this data using python:

````py
import requests
response = requests.get('http://api.nbp.pl/api/exchangerates/rates/c/usd/last/10/?format=json')
print(response.text) # it's just a regular string
````

* you can transform this data to python object using json.loads (this is called deserialization) 
````py
import json
responseDict = json.loads(response.text)
print(responseDict['currency']) # now it's a python dictionary and you can access its fields
````

* you can transform python object into json with json.dumps (this is called serialization) and send it to the sever:
````py
import json
import requests
mydata = {"Ala" : "Makota"}
response = requests.post(url, mydata) # send Ala to the server
````