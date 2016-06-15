## `GET /search`

### Parameters

| Name           | Type    | Required | Description                                              |
|----------------|:-------:|:--------:|----------------------------------------------------------|
| q              | string  | Yes      | Search term                                              |
| page[number]   | integer | Yes      | Zero indexed pagination page number to retrieve          |
| page[size]     | integer | Yes      | Pagination page size (default 50)                        |

#### Facet filter parameters
(Plural parameters are optionally multiple)

To comply with the [jsonapi](http://jsonapi.org) spec these filters are also available as `filter[PARAM_NAME]`.

##### All

| Name           | Type    | Required | Description                                              |
|----------------|:-------:|:--------:|----------------------------------------------------------|
| date_from      | date    | No       | e.g. 1829, 1900-12 or 1984-04-19                         |
| date_to        | date    | No       | e.g. 1829, 1900-12 or 1984-04-19                         |

##### Objects

| Name           | Type    | Required | Description                                              |
|----------------|:-------:|:--------:|----------------------------------------------------------|
| type           | string  | No       | e.g. Model locomotive                                    |
| people         | string  | No       | Associated people e.g. Robert Stephenson                 |
| organisations  | string  | No       | ALIAS for "people" e.g. Liverpool & Manchester Railway   |
| categories     | string  | No       | e.g. Locomotives and Rolling Stock                       |
| museum         | enum    | No       | NRM, SMG, NMeM or MSI                                    |
| on_display     | booelan | No       | Whether object is currently on display                   |
| location       | string  | No       | Object's current museum location (only if on_display)    |

##### People

| Name           | Type    | Required | Description                                              |
|----------------|:-------:|:--------:|----------------------------------------------------------|
| birth_place    | string  | No       | Name of place person was born                            |
| birth_date     | date    | No       | ALIAS for "date_from"                                    |
| death_date     | date    | No       | ALIAS for "date_to"                                      |
| places         | string  | No       | Associated geographical places                           |

##### Documents

| Name           | Type    | Required | Description                                              |
|----------------|:-------:|:--------:|----------------------------------------------------------|
| type           | string  | No       | e.g. Engineering                                         |
| people         | string  | No       | Associated people e.g. Robert Stephenson                 |
| organisations  | string  | No       | ALIAS for "people" e.g. Liverpool & Manchester Railway   |
| places         | string  | No       | Associated geographical places                           |
| image_licences | string  | No       | Licence types for imagery                                |
