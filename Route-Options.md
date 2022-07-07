When you add a new route, you need three basic elements: the `method`, the `path`, and a `handler`. These are passed to your server as an object, and ca be as simple as the follwing:
```javascript
server.route({
	method: 'GET',
	path: '/',
	handler: (request, reply) => {
		return 'Hello world';
	}
});
```
# options.method
`string | array<strings> | required`

The method opetion can be any valid HTTP method. The route above responds to a single method `GET`, but you can also define multiple by passing an array of strings.
```javascript
server.route({
	method: ['PUT','POST'],
	path: '/customer',
	handler: (request, reply) => {
		return 'Good job!';
	}
});
```
# options.path
`string | required`

The path option must be a string, though it can contain named parameters. To name a parameter in a path, simply put `:` at the begin. For example:
```javascript
server.route({
	method: 'GET',
	path: '/hello/:user',
	handler: function (request, reply) {
		return `Hello ${request.params.user}!`;
	}
});
```
In this example, you have the `:user` in your path, which will make the value provided on the path during the request to be stored in the object `request.params` with the handler. So, if you request the `/hello/ferris`, you will get `Hello ferris!` as a response.



## Optional parameters on path
In the previous example, the `user` parameter is required, if you request `/hello/bob` or `/hello/susan` will work, but a request to `/hello` will not. To make the parameter optional, simple put a `?` (question mark) at the end of the paramenter's name. Let's check the same route as above, but with an optional parameter:
```javascript
server.route({
	method: 'GET',
	path: '/hello/:user?',
	handler: function (request, reply) {
		const user = request.params.user ? request.params.user : 'stranger';
		return `Hello ${user}!`;
	}
});
```
Now if you request `/hello/sloan` will reply with `Hello sloan!` and a request to `/hello` will reply with `Hello stranger!`.


# options.handler
`(async) function | required`

The route handler function performs the main business logic of the route and sets the response.

It can be a normal function:
```javascript
server.route({
	method: 'GET',
	path: '/hello',
	handler: function (request, reply) {
		return 'Hello world';
	}
});
```

Or an arrow function:
```javascript
server.route({
	method: 'GET',
	path: '/hello',
	handler: (request, reply) => {
		return 'Hello world';
	}
});
```

Or an asyncronous function:
```javascript
server.route({
	method: 'GET',
	path: '/hello',
	handler: async (request, reply) => {
		return 'Hello world';
	}
});
```

# options.config
`object | optional`

Each route can be configured to define authentication and validation rules for requests.

# options.config.auth
`async function | optional`

Build-in 
 - `false` to disable authentication (*default*);
 - `function`

# options.config.validate
