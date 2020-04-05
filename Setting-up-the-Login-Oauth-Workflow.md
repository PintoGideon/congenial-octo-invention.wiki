### Server

Here is an overview of the workflow.

1. We will first create an `auth` object which will interact with the Google server. The `auth` object is created using the ```googleapis``` npm package.

2. We will generate an `authURL` which points to Google's consent form. The Google server will redirect to the client with a code. We will also export a `logIn` function which takes this code as an input and generates a `token`. The function then communicates with the Google's People API to get the relevant info of the user that's signing in.

3. We have 3 root-level graphql query fields.One query field for generating the `authUrl `and two mutations fields for `logOut` and `logIn.`

4. We will create resolver functions for the query fields. The `auth resolver` returns an `authURL`. The l`ogIn mutation` receives a code as an input. It creates a random token. We then pass in the code, token and the db to a login function via google. We then interact with the Google's people api and pass the code to retrieve the user.

5. If the user already exists in the DB, we just update the user with newer updates. We will create a new user if the user does not exist.

6. The `logOut mutation` just returns an empty object with the property `didRequest` set to true.

7. We will create a Login Component to enable the user to sign in via the client. When the user clicks the SignIn button, we will query the `authURL` field. When successfully authorized, Google will redirect the user to the client url specified in the Google Developer Console (http://localhost:3000)

8. The `useEffect` hook is created to check if a code exists in the url parameter, once the user has been redirected to the login component. If it does, we will run the `logIn mutation` and pass in the code as input.

9. Once the `logIn mutation` is successful, we will redirect the user to their own separate page.

 
### Setting up type definitions for the graphql api.

Note: This are bits and pieces of the larger puzzle.

```javascript
import {gql} from 'apollo-server-express'

const typeDefs = gql `type Mutation { 
logIn(input:LogInInput):Viewer!
}`
```
The Google consent form redirects back to the login for with a code. The Login Mutation expects that and generates a token for the user. It also registers the user in the MongoDB database

The logIn Mutation returns the details of the user.

```javascript
Mutation :{
logIn:async(_root:undefined, {input}:LogInArgs, {db}:{db:Database})=>{.......}
}
```


