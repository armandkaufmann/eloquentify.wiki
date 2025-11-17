# Running Database Queries

### Retrieving All Rows From a Table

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

### Retrieving a Single Row / Column From a Table

If you just need to retrieve a single row from a database table, you may use the `Eloquentify\Query` `first` method. This method will return a single object:

```JS
const users = await Query.from('users').first();

return user.email;
```

To retrieve a single row by its `id` column value, use the `find` method:

```JS
const user = await Query.from('users').find(3);
```

## Aggregates

The query builder also provides a variety of methods for retrieving aggregate values like `count`, `max`, `min`, `avg`, and `sum`. You may call any of these methods after constructing your query:

```JS
import {Query} from "eloquentify";

const users = await Query.from('users').count();

const price = await Query.from('orders').max('price');
```