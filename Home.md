# Project
The project is has 3 parts;
+ a REST API server (`backend/api`)
+ a static assets server for frontend SPA (`backend/api`)
+ a single page application (`frontend`)

# REST API

## Server
The API server (`/backend/api/server`) is a class that takes an option object as a constructor with the following structure:

```
{
   host: 'localhost',                    // host of the server
   port: 3000,                           // port of the server
   routes: [ route1, route2, ... ]       // array of hapijs standard route objects
   dbAdapter: new dbAdapter(options)     // see "database" section below
}
``` 
To launch the server, one must call its `async init()` and then `async start()` methods.

## Routes

### GET: /persons/id
Obtain a person by its id 
 
**Return codes**
+ 200 (person with provided id exists) 
+ 404 (person with provided id does not exists) 
 
 **Example value**
 
 GET: /persons/1
 ```
 {
	 "id": "1",
	 "firstname": "john",
	 "lastname": "smith",
	 "telephone": "+32 45 456789"
 }
 ```

 ### GET: /persons/search
Search for persons with one or more field that matches query params  

**Query parameters**
 + firstname
 + lastname
 + telephone
 
**Return codes**
+ 200 (Object with array of matched persons, empty if no match) 
 + 400 (Unknown query param) 

 **Example value**
 
  GET: /persons/search?lastname=s&telephone=2&
 ```
 {
	 persons: [{
		 "id": "1",
		 "firstname": "john",
		 "lastname": "smith",
		 "telephone": "+32 45 456789"
	 }, {
		  "id": "2",
		 "firstname": "mike",
		 "lastname": "Jones",
		 "telephone": "+77 21 9999999"
	 }]
}
 ```

### PATCH: /persons/id

Update one or more field of a person

**Return codes**
+ 204 (Update successful)
+ 400 (Invalid payload; invalid field name, empty payload)

**Exemple payload**

PATCH: /persons/34
```
{
	"firstname": "Georges",
	"telephone": "+55 67 653654"
}
```

### POST: /persons

Create a new person

**Return codes**
+ 204 (Update successful)
+ 400 (Invalid payload; invalid field name, empty payload)

**Exemple payload**

POST: /persons
```
{
	"firstname": "Joe",
	"lastname": "Andrews",
	"telephone": "+65 34 45456779"
}
```

## Database

The database layer in the business logic of routes handlers is abstracted by an interface referred to as `dbAdapter`.  A valid `dbAdapter` is a JS object that have `Model` interfaces as named attributes (each name represents its resource). The `Model` interface has the following `async` functions:

### search  
Search for models that matches some criteria

- **params**
`options: object` object with keys corresponding to model fields and values to search
- **returns**
An array of models that matches searching criteria (empty array if no matches)

### findById
Find a model by its Id

- **params:** 
`id: integer` the id of the wanted model   
- **returns**
The model that have the given id or `null` if doesn't exist

### findAll 
Get all records of model

- **params**
	No params
- **returns**
	An array with all records of the model (empty if there is no records)
	
### update  
Update fields of model record
- **params**
	 `id: integer` The id of the model record to update
	 `values: object ` The field and values to update
- **returns**
	No returns
	
### create 
Create a new record of model
- **params**
	 `values: object ` The field and values of the new model record
- **returns**
	No returns
	
### delete
Delete model record with the given id

- **params**
`id: integer` The id of the model record to delete
- **returns**
	No return

### flush
Delete all records of model

- **params**
	No return
- **returns**
	No return

The default `dbAdapter` is implemented on top of `sequelize` an ORM, to be able to use `postgres`,  `mysql`, `mssql` and `sqlite` only by modifying the config file.  It is name `SequelizeDbAdapter`. 
To use the `SequelizeDbAdapter`, your db must have a table `person` corresponding to:
```
CREATE TABLE person (
	id         INTEGER PRIMARY KEY,
	firstname  TEXT NOT NULL,
	lastname   TEXT NOT NULL,
	telephone  TEXT NOT NULL
)
```
Id must auto increment !

/!\ 
To gain some time, use the provided `sqlite` database in `/backend/api/test/test.db` 
/!\



##  Frontend

The frontend is a single page application bundled in a single `.js` file.
The REST API is abstracted with a shared object across `smart React components` (see dumb/smart components [here](https://medium.com/@dan_abramov/smart-and-dumb-components-7ca2f9a7c7d0)). It is located in `/frontend/business/api.js` and has the following interface:

### getPerson
Fetch person with the given id
+ **params**
`id: integer` the id of the wanted person   
+ **returns**
	The person that have the given id or `null` if doesn't exist

	
### searchPerson
Search for persons that matches some criteria

+ **params**
`options: object` object with keys corresponding to person fields and values to search
+ **returns**
An array of persons that matches searching criteria (empty array if no matches)

### updatePerson
Update fields of person

+ **params**
`id: integer` The id of the person to update
`values: object ` The field and values to update
+ **returns**
`true` if the updating succeded `false` otherwise

### createPerson
Create a new person

+ **params**
`values: object ` The field and values of the new person
+ **returns**
`true` if the creation succeded `false` otherwise

## Directories layouts

### /backend/api
```
database/                           ===> database layer
	sequelizeDbAdapter/         ===> sequelize db adapter
		models/	            ===> definition of models
		person.js	    ---> definition of person model
		index.js            ---> sequelize db adapter entry point
routes/                             ===> api routes definition
	index.js	            ---> routes definition entry point
handlers/			    ===> api business logic
	index.js		    ---> api business logic entry point
	persons.js		    ---> person resource business logic
server/				    ===> api server definition
	index.js		    ---> api server entry point
test/				    ===> tests definitions
	persons-test.js		    ---> tests of person resource
	test.db			    ---> testing sqlite database
node_modules/			    ===> dependencies
index.js			    ---> api server app
package.json			    ---> dependencies manifest
config.json			    ---> config file

```
### /backend/assets/web_app_server
```
node_modules\       ---> dependencies
package.json        ---> dependencies manifest file
config.json         ---> config file
index.js            ---> entry point of server app
```
### /frontend
```
css/                                            ===> stylesheets
	main.css				---> main stylesheet
dist/						===> bundle directory
	bundle.js				---> spa one file bundle
js/						===> javascript sources
	business/				===> api access logic
		api.js				---> api access logic entry point
	components/				===> dumb react components
		confirmOrCancelButtonGroup.js	---> component that is a groups of buttons (confirm and cancel)
		navbar.js	 		---> top navigation bar
		personInfosForm.js		---> group of three textfields to enter persons infos + validation
		personsTable.js                 ---> table for person infos
		textField.js			---> textfield with validation mechanism
	containers/				===> smart react components
		app.js				---> main app layout
		createPersonForm.js		---> create a person page
		searchPersonForm.js	        ---> search a person page
		updatePersonForm.js		---> update a person page
	index.js				---> app entry point
node_modules/				        ===> dependencies
.babelrc				        ---> transpiler config file
config.json					---> spa config file
index.html					---> main web page to stick spa
package.json					---> dependencies manifest
webpack.confing.js				---> bundler config file
```


