# Condition Data Sources

Whenever a data source is added during configuration building, it gets stored in a collection and will participate 
in the final configuration object.

There will be times, however, where we might want to exclude certain data sources based on some arbitrary condition 
that the developer knows (meaning the configuration builder doesn't know).  How can the developer add a data source 
conditionally?

Any developer could probably go with something like this:

```javascript
import wjConfig, { Environment } from "wj-config";

const env = new Environment(window.env.MY_APP_ENVIRONMENT, ['Dev', 'PreProd', 'Prod']);
const builder = wjConfig();
if (someFunctionThatReturnsTrueIfTheDataSourceShouldBeAdded()) {
    builder.addXXX(...);
}
export default await builder
    .includeEnvironment(env)
    .createUrlFunctions('api')
    .build()
    ;
```

The above definitely works, but kills the fluent syntax of the configuration builder.  There's a more succint way of 
doing this, and is to condition the data sources using the builder's `when()` function:

```javascript
import wjConfig, { Environment } from "wj-config";

const env = new Environment(window.env.MY_APP_ENVIRONMENT, ['Dev', 'PreProd', 'Prod']);
const config = wjConfig()
    .addXXX(...)
    .when(e => someFunctionThatReturnsTrueIfTheDataSourceShouldBeAdded())
    .includeEnvironment(env)
    .createUrlFunctions('api')
    .build()
    ;
export default await config;
```

The above reads like this:

> Add the XXX data source only when `someFunctionThatReturnsTrueIfTheDataSourceShouldBeAdded()` returns true.

The  `when()` function applies to the last-added data source and its call must come immediately after adding the data 
source or immediately after naming the data source using the builder's `name()` function, which incidentally goes by 
the same rules.

## The Parameter in the Predicate Function of when()

If you read the previous example carefully, you'll notice that the function signature declares the `e` parameter.  But 
what is this about?  Well, `e` carries the environment object (an object of type `Environment`), but only if a call to 
the builder's `includeEnvironment()` function is made.  If this call does not exist, then `e` will be `undefined`.

Feel free to use the information and functions provided by the environment object to your benefit in any way you see 
fit, or feel free to completely ignore it.  It is there for your convenience and it is in no way required.
