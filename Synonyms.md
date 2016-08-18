# Without mappping and re-indexing

- 1) Add in .corc the elasticsearchAdmin property and define the host with a user who can update the settings of the elasticsearch database

```
  "elasticsearchAdmin": {
    "apiVersion": "2.3",
    "host": ""
  }
```
- 2) run ```node synonyms/deploy-synonyms.js```
- 3) Add new synonyms in the file [synonyms.json](https://github.com/TheScienceMuseum/collectionsonline/blob/synonyms/synonyms/synonyms.json) and repeat the step 2.
