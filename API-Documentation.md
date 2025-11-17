# Running Database Queries

## Retrieving All Rows From a Table

You may use the `from` method provided by the `Eloquentify\Query` to begin a query. The `from` method returns a fluent query builder instance for the given table, allowing you to chain more constraints onto the query and then finally retrieve the results of the query using the `get` method:

```JS
import {Query} from "eloquentify";

const users = await Query.from('users').get();
```

The get method returns an array of objects containing the results of the query. You may access each column's value by accessing the column as a property of the object:

```JS
import {Query} from "eloquentify";

const users = await Query.from('users').get();

users.map((user) => console.log(user.name))
```