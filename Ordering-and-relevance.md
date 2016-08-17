# Search order and relevance

## Relevance
 
Matches in the following should have a significant effect on relevance.

  * Accession number match, an exact match should display just that result
  * Title / Name match
  * Maker (person) match 
  * User (person) match
  * Description (see proximity below)
  * Object name (and synonyms)

  NB: Close proximity of terms ("IBM computer" should rank *far* higher than an object with both terms separately)


==== Order ==== 
 
Boosting by category:

The following categories are downgraded if other categories are present: Art / Models / NRM photographs / NRM Documents / NRM Railway Posters / NRM Pictorial Collections. Be good to investigate / come up with a solution that allows us to add/modify these over time, with a + or - (or numeric) weighting.

Objects are boosted by:

  * On display
  * Image
  * If it includes approved web description
  * Google hit count (TBI)

NB. This is by no means a complete list, rather a first pass.
 
People / Organisation are boosted by:

  * Includes note field (biog)
  * Includes birth date
  * Includes death date
 
## Archives 

As a first pass, these should have a slightly lower ranking then objects on the 'all tab' (e.g. see for example the current “analytical engine” results)

This is very much a work in progress/first pass, feel free to add suggestions.

## Recall vs Precision 

  NB: The current number of results returned trails off to irrelevance, we should look at how to contain this to relevant results.

## Autocomplete 

* Titles (object and archive names)
* People (names)
* Categories

## Synonyms

Need to expand this section and choose of technical solution, but basically "Train" should return "Locomotives". This ideally should live in config files in order to be easily maintainable.
 