### Server({ options })
```javascript
'use strict';
const slsRouter = require('serverless-aws-router');
const Joi = require('joi');
const server = new slsRouter.Server({
	Joi, //Required
	joiOptions : { //Optional
		abortEarly: true, //Optional
		allowUnknown: false, //Optional
		cache: true //Optional
	},
	wrapResponse: true, //Optional, default true
	auth : { //Optional
		method: 'jwt', //Default 'jwt'
		function: null //Default null
	},
	parseQueryString: false //Optional, default false (v1.1.0+)
});
server.route({
	method: 'GET',
	path: '/',
	handler: async (request, reply) => {
		return reply.response({ Hello : "World!" });
	}
});
module.exports.handler = (event, context, callback) => server.handler(event, context, callback);
```
First, create a new `slsRouter.Server()`, then add your routes to the server, and finally export the `server.handler()` that will receive the serverless requests.

#### Server Options
The server options control the behavior of the server object.

##### server.options.Joi `object | mandatory`
To avoid versioning problems between the Joi library, add the [Joi](https://www.npmjs.com/package/joi) package globally in your project, and pass it when you are creating a new server.

##### server.options.validationAllowUnknown `deprecated` `boolean | optional` (v1.0.10+)
Default value: `false`

When `true`, allows `Joi` validation object to contain unknown keys which are ignored.

Note: This option was deprecated, please use `joiOptions.allowUnknown` instead.

##### server.options.joiOptions `object | optional` (v1.0.13+)
Default value: `undefied`

Overwrite `Joi` default options, please see [Joi documentation](https://joi.dev/api/#anyvalidatevalue-options) for all possible options.

##### server.options.wrapResponse `boolean | optional` (v1.0.7+)
Default value: `true`

Used to indicate if all response data should be wrapped before the final response.

If set to `false` the `reply` will always act as `reply.raw().response(content)`.

##### server.options.parseQueryString `boolean | optional` (v1.1.0+)
Default value: `false`

If set to `true` the system will auto try to parse first the query string values using `JSON.parse()` and then parse the fields using [qs.parse()](https://github.com/ljharb/qs).


When is `false`:
```javascript
// GET /endpoint?foo[bar]=baz
request.query = {
	"foo[bar]": "baz"
};
```

When is `true`:
```javascript
// GET /endpoint?foo[bar]=baz
request.query = {
	"foo": {
		"bar": "baz"
	}
};
// GET /endpoint?foo[bar]=1&foo[baz]=2
request.query = {
	"foo": {
		"bar": 1,
		"baz": 2
	}
};
// GET /endpoint?foo[bar][baz]=foobarbaz
request.query = {
	"foo": {
		"bar": {
			"baz": "foobarbaz"
		}
	}
};
// GET /endpoint?foo={"bar": "baz"}
request.query = {
	"foo": {
		"bar": "baz"
	}
};
// GET /endpoint?foo[bar]={"baz": "foobarbaz"}
request.query = {
	"foo": {
		"bar": {
			"baz": "foobarbaz"
		}
	}
};
```

##### server.options.auth `object | optional`
Default value: `{ method : 'jwt', function : null }`

Sets the default method to be used to authenticate requests.

###### server.options.auth.method `string | mandatory`
Default value: `jwt`

Define the authorization method, which can be:

 - `jwt` - by default the server will use JWT to authenticate and validate requests.
 - `custom` - sets authorization to use a custom function to authenticate requests. This method will only work together with the `function` option.

###### server.options.auth.function `async function(event, route, request) | optional`
Default value: `null`

This option will only work when the `method` is set to `custom`, and the function must return:
 - `null` - if the authorization fails.
 - `object` - an object with the will be saved (shallowly copied) into `request.auth.credentials` and will set `request.auth.isAuthenticated` to `true`. 
