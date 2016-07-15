[Page.js](https://visionmedia.github.io/page.js/) manage all our ajax requests.

# Routes

[client/main.js](https://github.com/TheScienceMuseum/collectionsonline/blob/master/client/main.js) is where the routes and handlers for these routes are defined. When the browser attempt to access a url Page.js will try to catch the url and execute the handler linked to this url:

```  page('/search/:type', load, render, listeners);```

here the url /search/:type will execute in order the load render and listeners callbacks.

**Even when the page is loaded normally (without any ajax request) page.js will try to match the url and call the callback link to the route. This will send this time another ajax request**

## Search route ([clien/routes/search.js](https://github.com/TheScienceMuseum/collectionsonline/blob/master/client/routes/search.js))

```
  page('/search', load, render, listeners);
  page('/search/:type', load, render, listeners);
```

The :type parameter match people, objects or documents

### Load

### Render

### Listeners


