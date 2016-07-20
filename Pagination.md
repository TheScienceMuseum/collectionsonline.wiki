# Pagination

The pagination is displayed by the partial [search/pagination.html](https://github.com/TheScienceMuseum/collectionsonline/blob/eff4aef122edeacf7db28cd647d3a069cdd26810/templates/partials/search/pagination.html). The main data use by the partial is stored on the object pagination. This object is build by [lib/transform/search-results-to-template-data.js](https://github.com/TheScienceMuseum/collectionsonline/blob/master/lib/transforms/search-results-to-template-data.js) and especially by the [createPagination function](https://github.com/TheScienceMuseum/collectionsonline/blob/eff4aef122edeacf7db28cd647d3a069cdd26810/lib/transforms/search-results-to-template-data.js#L84-L99)

## The pagination object

```
{
    totalPages: 
    pageNumber: // from 1
    isFirst: 
    isLast: 
    isPageSize50: 
    isPageSize100:
    links: {
      self
      first
      last
      prev
      next
    }
}
```

- createPagination(queryParams, results, rootUrl)
  - initialise pageNumber (index from 0) and pageSize from queryParams properties
  - intialise page variable by calling Pagination.page
- Pagination.page(currentPageNumber, totalPages, opts)
  - currentPageNumber is pageNumber
  - totalPages is results.meta.total_pages
  - opts is an object with one property, createPageLink which is a function
  
