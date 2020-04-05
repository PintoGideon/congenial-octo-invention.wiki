### Server


Setting up type definitions for the graphql api.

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


