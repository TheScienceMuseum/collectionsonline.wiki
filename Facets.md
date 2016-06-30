## All (and Objects)

| **Label**  | **Document** | **Index Field**     | **Multiple**  | **Example**       | **Notes**      |
|----------|-----------|--------|-----------|--------------------------------|----------------------------|
| **Category** | obj | categories  | Yes      | Locomotives and Rolling Stock  |            |
|          | doc | n/a             |        |                           |                            |
|          | agent | n/a           |        |                            |                            |
| **Maker** | obj | lifecycle.creation.maker  | Yes      | George Stephenson  |            |
|          | doc | `missing` (creator)         |                                  |                            
|          | agent | n/a           |        |                            |                            |
| **Date**     | obj | creation.date   | No | 1829                       | This facet is a to/from filter |                      
|          | doc | `missing`       | Yes | 1829                           |                            |
|          | agent | birth.date / death.date | to - from | 1829                        |                            |
| **User**     | obj | lifecycle.creation.agents        | Yes | Liverpool & Manchester Railway or Robert Stephenson | Could be an organisation or person (based on 'individual' field) |  
|          | doc | `missing` |  |  | |
|          | agent | n/a   |  |  | |
| **On Display** (AKA Museum)| obj | `missing`    | No     | NRM, SMG, NMeM, MSI displayed as 'National Railway Museum', 'Science Museum', 'National Media Museum' and 'Museum of Science and Industry' with an additional 'All' checkbox / values OR'd |  This value will come from object.location.facility.site (or similar) |
|          | doc | n/a             |       |                            |                            |
|          | agent | n/a           |        |                            |                            |
| **Location** | obj | `TBA`    | No | Gallery Name  | This will come from Location->Facility.room |
|          | doc | n/a             |      |                             |                            |
|          | agent | n/a           |        |                            |                            |
| **Type** | obj | object.name    | Yes | Thesaurus term (various sources) - for example, model locomotive or railway model| Need to decide if we use object 'name' or 'terms' (or both?) [we'll use object.name for now]; if object names we need to split on semicolon; in index. Some of the 'Term' values are legacy navigation terms (NRM Nav)|
|          | doc | `missing`             | Yes       |  Thesaurus term (UKAT) for example 'Engineering' - could clash with object terms above (need to re-evaluate as project progresses)     |              |
|          | agent | n/a             |        |           |              |
| **Place** | obj | lifecycle.created.places  | Yes | Manchester  | Need to decide what to do when location isn't suitable for facet (ie. it's too long) |
|          | doc | `missing`         | Yes       |           |              |
|          | agent | n/a             |        |           |              |
| **Image Licence**  | obj | `missing`          | Yes       | CC BY-NC-SA  / Commercial    | There could be multiple images assigned to a record each with differing licence terms                           |
|          | doc | `missing`        | Yes       | CC BY-NC-SA         |                            |
|          | agent | `missing`        | No       | CC BY-NC-SA     |                            |

## People (and Organisations)

| **Label**    | **Doc/Index Field**     | **Multiple**  | **Example**             | **Notes**      |
|----------|---------------------|-----------|--------------------------------|----------------------------|
| **Occupation** | occupation        | Yes       | railway engineer / civil engineer     |                            |
| **Place born** | location.name        | No       | Willington Quay     |                            |
| **Date born** | lifecycle.birth        | No       | 1981     |                            | The date-range facet should match if either the born or died date falls within it's values (ie. was the person or company active better the two selected dates)
| **Date died** | lifecycle.death      | No       | 1981     |                            | See above, the facet to-from should match if the person/company was alive/active during the selected range.
| **Organisation** | sub_type  | No       |  'organisation' or 'person' |                           |

## Documents/Archives

| **Label**    | **Doc/Index Field**     | **Multiple**  | **Example**             | **Notes**      |
|----------|---------------------|-----------|--------------------------------|----------------------------|
| **Archive** | fonds.summary_title        | No       | The Babbage Archive     |          |
| **Format** | `missing`     | Yes       | bound volume, large format document or photograph   |  |            
| **Date** |  `missing`        | Yes       | 1891      | Could have both single and to-from values                           |
| **Place** |  `missing`        | Yes             | London                           |
| **Type** |  `missing`        | Yes             | Engineering                    | thesaurus term (UKAT) |
| **Creator** |  `missing`        | Yes             | Charles Babbage                           |
| **Organisation** |  `missing`         | Yes             | Ferranti Ltd                           |
| **Image Licence**  | `missing`          | Yes       | CC BY-NC-SA  / Commercial  etc.  | There could be multiple images assigned to a record each with differing licence terms                           |

***

### Example records
* Object: 1862-5 (Rocket)
* Agent: smgc-agent-2735 (Robert Stephenson)
* Document/Archive (fonds level): BAB (The Babbage Archive)
* Document/Archive (nested level): BAB/A/001 (The first drawing of the circular arrangement of the new engine)
http://archives.sciencemuseumgroup.ac.uk/Details/archivescience/110000028