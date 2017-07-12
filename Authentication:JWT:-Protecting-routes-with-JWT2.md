This article outlines how to authenticate responses with [JWT](https://github.com/dwyl/learn-json-web-tokens) using [hapi-auth-jwt2](https://github.com/dwyl/hapi-auth-jwt2). See [Authentication:JWT:-Login-and-Logout-with-JWT2](https://github.com/cremalab/hapi-react-boilerplate/wiki/Authentication:JWT:-Login-and-Logout-with-JWT2) for a guide on creating a login form/routes.

Simple authentication with JWT is useful if you want to protect API requests from unauthenticated users. This method is recommended if you only want to authenticate JSON API routes and will leave all unauthenticated/unauthorized responses in a client/consumer application.

* Install [hapi-auth-jwt2](https://github.com/dwyl/hapi-auth-jwt2): `npm install hapi-auth-jwt2 --save`
* Create an authentication plugin:

**server/jwtAuth/index.js**
```js
// file: server/jwtAuth/index.js

const hapiJwt = require('hapi-auth-jwt2')

// The function that compares the decoded token to something
// in your app (database, memory, etc.) to determine if the
// authentication attempt is valid
function validateToken(decoded, request, callback) {
  // Use the decoded object to do a lookup to see if this is a user
  // in your system, and that they can log in. Psuedo-code:
  database.users.find(decoded.id).then((user) => {
    if (!user) { return callback(null, false) }

    return callback(null, true, user)

    // arguments for callback function are:
    // (error, isValid, credentials)
    // The credentials object is attached to the request object
    // and can be accessed in your route handlers:
    // (request, reply) => request.auth.credentials # { id: 'whatever' }
    // (request, reply) => request.auth.isAuthenticated # true
  })
}

// Plugin Registration function
exports.register = (server, options, next) => {
  // register JWT plugin on server
  server.register(hapiJwt, function (err) {
    if(err) console.error(err)

    server.auth.strategy('jwt', 'jwt',
    { key: process.env.JWT_SECRET,  // Set this in your .env file, keep private
      validateFunc: validateToken,  // validate function defined above
      verifyOptions: { algorithms: [ 'HS256' ] } // pick a strong algorithm
    })

    // Authenticate all routes with this strategy by default:
    server.auth.default('jwt')
    
    // Registration done, continue
    next()
  })
}

exports.register.attributes = {
  name: 'jwtAuth'
}
```

Then, in plugins that will use JWT auth on their routes, register `jwtAuth` as a dependency.

**server/someOtherPlugin/index.js**
```js
// file: server/someOtherPlugin/index.js

const routes = require('./routes/someOtherPluginRoutes.js')

exports.register = (server, options, next) => {
  server.route(routes)
  next()
}

exports.register.attributes = {
  name: 'someOtherPlugin',
  dependencies: ['jwtAuth'], // register as a dependency so Glue loads these in the right order
}
```

**server/someOtherPlugin/routes/someOtherPluginRoutes.js**
```js
module.exports = [
  {
    method: 'GET',
    path: '/api/tasks',
    handler: handlers.index,
    config: {
      auth: 'jwt, // not necessary if you've set jwt as default auth
      description: 'Lists private infos',
      tags: ['api'],
      response: {
        schema: responses.infoList,
      },
    },
  },
  {
    method: 'GET',
    path: '/api/freeInfo',
    handler: handlers.index,
    config: {
      auth: false, // Does not attempt to validate JWT
      description: 'Public route, returns cool free info',
      tags: ['api', 'public'],
      response: {
        schema: responses.infoList,
      },
    },
  },
]
```

Then you can do stuff with the credentials/authentication in your route handlers.

**server/someOtherPlugin/handlers/someOtherPluginHandlers.js**
```js
module.exports = {
  index(request, reply) {
    const { isAuthenticated, credentials } = request.auth
    let criteria = { public: true }
    
    if (isAuthenticated) {
      criteria = { public: false, user_id: credentials.id }
    }

    return database.info.find(criteria).then(info => reply(info))
  }
}
```