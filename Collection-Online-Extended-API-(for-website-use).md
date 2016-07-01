# Why extending the [Collection Online API](https://github.com/TheScienceMuseum/collectionsonline/wiki/Collections-Online-API)?

The API syntax for the filters query parameters of a search request is based on the [JSONAPI](http://jsonapi.org/format/) standard:

- Occupation filter containing one value
```
/search?q=ada&filter[occupation]=mathematician
```
- Occupation filter containing multiple values
```
/search?q=ada&filter[occupation]=mathematician,poet,musician
```

**Note: The type of the filter is string for the two requests above**

Unfortunately it is impossible to build a request format for a filter containing multiple values (csv format) with a html form (checkbox inputs) and without javascript. So to allow users to use the facets on the website we need to extend the query parameters format of the API.

**Note: This extended API is available for the json requests but is only expected to be used for the website requests. We recommend to use the more friendly API syntax described in the [Collection Online API](https://github.com/TheScienceMuseum/collectionsonline/wiki/Collections-Online-API) for the json requests.

# Filters query parameters syntax

###### People

| Name           | Type    | Required  | Description                                                           |
|----------------|:-------:|:--------:|-----------------------------------------------------------------------|
| qp[occupation]     | string or array  | No       | Occupation of the person                                 |

The type of the filter can be either string if the parameter contain only one value or array if it has multiple values. Adding multiple time the same query parameter will crate the type array. **Using the [val1, val2] will only create a string value**

Example:

- One value:
```
/search?q=ada&qp[occupation]=mathematician
```

- Multiple values
```
/search?q=ada&qp=[occupation]=mathematician&qp=[occupation]=musician
```

