## SERPS (Search Results page)

These are the fields to be pulled though onto the SERPS page. [`field`] denotes field in the index this should be taken from, where multiple items (e.g. [`field1`, `field2`]) are fallbacks.

### Object
* **Image**: 320x240px (4x3 aspect entropy crop) (naturally 272x204px on large screens) [`???`]
* **Title**: Stephenson's Rocket [`title`]
* **Category**: Locomotive and rolling stock [`category`]
* ~~**ObjectName**: Steam locomotive (object name or term)~~
* **Date**: 1890 (or 1890 - 1910) [`lifecycle.creation.date`]
* **Icons**: object icon + on display (if on display) [`???`]
* **Graph text (if no image)** [`description`, `title`, `summary_title`]

### Archive (fonds - no `parent` field)
* **Image**: 320x240px (4x3 aspect entropy crop) (naturally 272x204px on large screens) [`???`]
* **Title**: The Charles Babbage Papers [`title`]
* **Date**: 1890 - 1910 [`???`]
* **Icons**: archive folder icon
* **Graph text (if no image)**: extent field [`???`]

### Archive (doc)
* **Image**: 320x240px (4x3 aspect entropy crop) (naturally 272x204px on large screens) [`???`]
* **Title**: End view of inning printing paper (may need to truncate) [`title`]
* **Archive Name**: The Charles Babbage Papers (may need to drop this one?) [`fonds.summary_title`]
* **Date**: 1890 - 1910 [`???`]
* **Icons**: archive document icon
* **Graph text (if no image)**: extent field [`???`]

### People (or Orgs)
* **Image**: 384px wide [`???`]
* **Name**: Charles Babbage [`name`, `summary_title`]
* **Occupation**: [`occupation`] ie. "occupation": "mathematician; computer pioneer",
* **Date**: 1890 - 1910 [`lifecycle.birth.date`] - [`lifecycle.death.date`]
* **Icons**: person icon
* **Graph text (if no image) [`description:type=brief biography`] (this is the short 1 line biog.)