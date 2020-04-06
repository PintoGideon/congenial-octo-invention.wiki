Cookies, when used with the `HttpOnly` flag, are not accessible through JavaScript and thus are immune to XSS. We can also set a `Secure` flag to a cookie to guarantee the cookie is only sent over HTTPS. These are some of the reasons why cookies are often used to store tokens or session data.

However, cookies _are_ vulnerable to a different type of attack - [**cross-site request forgery (CSRF)**](https://developer.mozilla.org/en-US/docs/Glossary/CSRF). CSRF, in a nutshell, is a type of attack that occurs when one is lured to a malicious website or email which causes the web browser to perform an unwanted HTTP request to another website which one is currently authenticated. This is an exploit of how the browser handles cookies.

Another flag for the cookie, the `SameSite` flag, was designed to counter CSRF attacks by ensuring that cookies are not sent with cross-site requests. Though the `SameSite` flag is new, it's supported by most major browsers. However, as of now, not all web browsers support this technology. So in the meantime, the best strategy to counter CSRF is to also include a token (e.g. `X-CSRF-TOKEN`) with every HTTP request to help ensure the intended user is making the request.

### Cookie Parser

To integrate cookies into our Node Express server app, we'll use the [`cookie-parser`](https://github.com/expressjs/cookie-parser) package provided to us by the Express team. `cookie-parser` helps parse HTTP requests and can be applied as an Express middleware. 

The `cookieParser()` function from `cookieParser` takes an optional `secret` parameter. If this `secret` is set, then cookies can be signed with this secret which will ensure that cookies aren't to be tampered with.

```javascript

import cookieParser from 'cookie-parser'

app.use(cookieParser(process.env.SECRET)

```

We'll want the `logIn()` and `logOut()` resolver functions in our API to be able to read and set a cookie depending on whether the viewer is logging in or logging out. To read or set a cookie, we'll need access to the `req` and `res` objects in our resolver functions. To have the `req` and `res` objects available in any resolver function that may need it, we'll want to introduce them in the context of our resolver functions.

The `context` function property of our Apollo Server constructor is run with the `req` and `res` objects for every request, so we can simply access these properties and pass them along as part of the context object for all our resolvers.

```ts
const server = new ApolloServer({
  typeDefs,
  resolvers,
  context: ({ req, res }) => ({ db, req, res })
});
```

we'll create a `logInViaCookie()` utility function that can be run as part of our `logIn()` resolver which will help the **user log-in via a cookie when a Google authorization code is not provided**.

### Cookie options

We can set a cookie with the `res.cookie()` function available from the `cookie-parser` package. When we set a cookie, we're able to pass an `options` object that will help us create a secure cookie. 

```ts
const cookieOptions = {
  httpOnly: true,
  sameSite: true,
  signed: true,
  secure: process.env.NODE_ENV === "development" ? false : true
};
```
At the end of the `logInViaGoogle()` function and after we've obtained a relevant user object, we'll use the [`res.cookie()`](https://expressjs.com/en/api.html#res.cookie) function from `cookie-parser` to set a new cookie with the key of `viewer`. For the value of this cookie, we'll use the `userId` of the user we've obtained.
```ts
// ...
import { Response } from "express";
// ...

const logInViaGoogle = async (
  code: string,
  token: string,
  db: Database,
  res: Response
): Promise<User | undefined> => {
  // ...
  // get user information
  // ...

  res.cookie("viewer", userId);

  return viewer;
};
```
In the third positional argument of `res.cookie()`, we'll declare the options of the cookie with the `cookieOptions` we've created above. We'll introduce one other option in this case which is the `maxAge` option which helps set the _maximum age_ of our cookie in Millisecond format. We wouldn't want this cookie to expire any time soon so for our case we'll set the expiration to 1 year.

```ts
 res.cookie("viewer", userId, {
    ...cookieOptions,
    maxAge: 365 * 24 * 60 * 60 * 1000
  });
```
The `logInViaCookie()` function will be fairly straightforward. It'll try to find a user document in our database using the viewer id retrieved from the `viewer` cookie that can be found in the _request_. We'll say that the `logInViaCookie()` function is to accept the user token, the `db` object, and the `req` and `res` properties. We'll set the type of the `req` property as the `Request` interface we'll import from `express`. This function will be a promise that when resolved successfully should return an instance of a `User` or `undefined`.


We'll use Mongo's [`findOneAndUpdate()`](https://docs.mongodb.com/manual/reference/method/db.collection.findOneAndUpdate/) method and we'll state that we're interested in finding the viewer where the id matches that from the viewer cookie in our `req`. Since our cookie is signed, we'll need to access it from the `signedCookies` property of `req`.


```ts
// ...
import { Request, Response } from "express";
// ...

const logInViaCookie = async (
  token: string,
  db: Database,
  req: Request,
  res: Response
): Promise<User | undefined> => {
  const updateRes = await db.users.findOneAndUpdate({ _id: req.signedCookies.viewer });
};
```



If this viewer is found, we'll update the `token` field with the most recent randomly generated token from logging in. We'll set the `returnOriginal` property to `false` since we're interested in retrieving the updated value.

```ts
// ...
import { Request, Response } from "express";
// ...

const logInViaCookie = async (
  token: string,
  db: Database,
  req: Request,
  res: Response
): Promise<User | undefined> => {
  const updateRes = await db.users.findOneAndUpdate(
    { _id: req.signedCookies.viewer },
    { $set: { token } },
    { returnOriginal: false }
  );
};

```

