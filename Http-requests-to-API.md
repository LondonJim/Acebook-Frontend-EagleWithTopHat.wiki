API: set of data, often in JSON format with specified 'endpoints. We want to access these endpoints to get certain bits of information. 

Fetch: used to request data from API. 
Axios: alternative to Fetch.
```
e.g. handleClick() {
axios.get('http://api.github.com/users')
.then (response => console.log(response))
}
```

After a request, you can append:
```
.then(res =>...)
```
to say what to do with the request once it is received