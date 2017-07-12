This article outlines how to set up a login form with corresponding routes. The principles can serve any authentication method, but for the sake of this example it will correspond to the [JWT2 Authentication example](https://github.com/cremalab/hapi-react-boilerplate/wiki/Authentication:-Protecting-routes-with-JWT2).

If you want to use a prebuilt solution, [hapi-login](https://github.com/dwyl/hapi-login) is a great, super-simple plugin for generating the login routes for you. But if you're cool you'll do it yourself.

You can either register a new `login` plugin entirely or register login routes in your existing authentication plugin. This example will register a new plugin.

**server/login/index.js**
```js
// Plugin Registration function
const routes = require('./routes/loginRoutes')

exports.register = (server, options, next) => {
  server.route(routes)
  next()
}

exports.register.attributes = {
  name: 'login',
  // if you're using an auth strategy, you'll want to register it
  // dependency since you'll likely want to persist authentication
  // within a route handler
  dependencies: ['jwtAuth'] // or 'yar' if you're using cookies to persist auth, etc.
}
```

**server/login/routes/loginRoutes.js**
```js
const Joi = require('joi')
module.exports = [
  {
    method: 'POST',
    path: '/api/login',
    handler: handlers.login,
    config: { auth: false },
    validate: {
      payload: {
        email: Joi.string().email().required(),
        password: Joi.string().required(),
      },
    },
  },
  {
    method: 'GET',
    path: '/api/logout',
    handler: handlers.logout,
    config: { auth: false },
  },  
]
```

**server/login/handlers/loginHandlers.js**
```js
const Boom = require('boom')
const Bcrypt = require('bcrypt') // use bcrypt to hash passwords.
const JWT = require('jsonwebtoken') // if using JWT

module.exports = {
  login(request, reply) {
    // look up user by email address in your database, whatever it is
    db.users.find(request.payload.email).then((user) => {
      if (!user) reply(Boom.unauthorized())
      const { password } = request.payload

      // check if the password is correct
      Bcrypt.compare(password, user.password, function (err, isValid) {
        if(!err && isValid) {
          // User exists, login info is valid! Store session info, set a cookie,
          // or otherwise handle a successful login. For JWT auth, you'd send back
          // a token to be stored, either by the client or in a cookie/session.
          const credentials = {
            name: user.name,
            id: user.id,
          }
          const token = JWT.sign(credentials, process.env.JWT_SECRET)

          // reply with token and credentials in payload. The client app will send
          // the token with every subsequent request 
          reply({ token, credentials }).code(201) 
        } else {
          reply(Boom.notFound(
            `Sorry, that username or password is invalid, please try again.`
          ))
        }
      })
    })
    .catch(err => reply Boom.wrap(err))
  },

  logout(request, reply) {
    // if you set a cookie or session on the server, clear it here.
    // For JWT you can just reply a 200 and have the client clear its
    // stored auth token
    reply({ message: 'You are cool' }).code(200)
  },
}
```

### Client
Here's an example of login/logout requests with [Axios](https://github.com/mzabriskie/axios). You could do the same with Fetch or any other HTTP library, as long as you set the `Authorization` header to be the received token.

```js
function submitLogin() {
  axios.post('/api/login', {
    email: 'support@cremalab.com',
    password: 'iAmSecure'
  })
  .then((response) => {
    // Authentication successful
    // Set axios config to add Authorization header to every request with  token
    axios.defaults.headers.common['Authorization'] = response.token
    doNextThing()
  })
  .catch((error) => {
    // Authentication failed
    alert(error.message)
  })
}

function logout() {  
  axios.get('/api/logout')
  .then(function (response) {
    axios.defaults.headers.common['Authorization'] = null
    doNextThing()
  })
  .catch(function (error) {
    // Authentication failed
    alert('you are trespassing')
  })
}
```