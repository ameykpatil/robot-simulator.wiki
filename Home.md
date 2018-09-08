# API Documentation
## Authentication APIs
#### Sign Up API
```
path: "/signup",
method: POST,
body: {
	"username":"amey",
	"password":"amey123"
}
```
#### Login API
```
path: "/login",
method: POST,
body: {
	"username":"amey",
	"password":"amey123"
}
```
#### Refresh API
```
path: "/refresh",
method: POST,
// session token in cookies or headers
cookies: { "session_token": <session token value> }
headers: { "session-token": <session token value> }
```
#### Logout API
```
path: "/logout",
method: POST,
// session token in cookies or headers
cookies: { "session_token": <session token value> }
headers: { "session-token": <session token value> }
```

## Recipe APIs
#### Create Recipe
```
path: "/recipes",
method: POST,
body: {
	"name": "recipe102",
	"prepTime": 2,
	"difficulty": 2,
	"vegetarian": true
}
// session token in cookies or headers
cookies: { "session_token": <session token value> }
headers: { "session-token": <session token value> }
```
#### List Recipes
```
path: "/recipes",
method: GET
```
#### Search Recipes
(same as previous but with query params)
```
path: "/recipes",
method: GET,
query: {
	"text": "rec",
	"prepTime": 2
}
```
#### Get Recipe
```
path: "/recipes/{id}",
method: GET
```
#### Update Recipe
```
path: "/recipes/{id}",
method: POST,
body: {
	"name": "recipe102",
	"prepTime": 2,
	"difficulty": 2
}
// session token in cookies or headers
cookies: { "session_token": <session token value> }
headers: { "session-token": <session token value> }
```