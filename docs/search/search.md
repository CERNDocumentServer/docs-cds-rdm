# How to search

This page explains how to use advanced search queries in CDS and how to narrow results with the filters in the search interface.


The options below can help you make your search more precise.

## Filters

After you run a search, you can use the filters in the left-hand panel to narrow the results without rewriting your query.

### Available filters

CDS search currently includes these filters in the user interface:

- **Publication date**: narrow results to a specific year or date range
- **Access status**: limit results to records such as **Open**, **[Restricted](../glossary.md#restricted)**, or **Metadata-only**
- **File type**: filter by file format
- **[Resource type](../glossary.md#resource-type)**: filter by the kind of record, for example publication, dataset, image, or other resource categories

<figure markdown>
![Publication date filter](images/filter-publication-date.png)
  <figcaption>Publication date filter.</figcaption>
</figure>

<figure markdown>
![Access status filter](images/filter-access-status.png)
  <figcaption>Access status filter.</figcaption>
</figure>

<figure markdown>
![File type filter](images/filter-file-type.png)
  <figcaption>File type filter.</figcaption>
</figure>

<figure markdown>
![Resource type filter](images/filter-resource-type.png)
  <figcaption>Resource type filter.</figcaption>
</figure>

### How to use filters

1. Run a search.
2. Look at the filters in the left-hand panel of the results page.
3. Apply one filter at a time to narrow the results.
4. Add more filters if you want to narrow the list further.
5. Remove a filter, or clear all filters, if the result list becomes too narrow.

Filters work together with your search query. For example, you can start with a query in the search bar and then use filters to narrow the results by publication date or resource type.

### Example of filtered results

In this example, the search results are narrowed by publication date, access status, and file type. Applying filters reduces the number of results and helps you focus on the records that match your needs more closely.

<figure markdown>
![Search results after applying filters](images/filtered-results-example.png){ width="900" }
  <figcaption>Results narrowed by publication date, access status, and file type.</figcaption>
</figure>

### When to use filters instead of a more complex query

Filters are often the easiest choice when:

- you already have a useful result list but want fewer results
- you want only a certain resource type
- you want records from a certain period
- you want to limit results by access status

!!! warning
    If you expect a record to appear but cannot find it, clear the active filters and try again. A filter may be excluding results that otherwise match your search.

## Advanced queries

Advanced queries help you search more precisely by using certain special characters or phrases, field names, and ranges.

### Search for one or more words

You can search for one word or several words. Several words find records that contain all of them: `open science` is the same search as `open AND science`.

<figure markdown>
![Search results for several words](images/default-search-results.png)
  <figcaption>Example result for `illuminating light`.</figcaption>
</figure>

This type of search looks for the words you enter in the most relevant fields of a record: title, creators and contributors, description, subjects, identifiers and DOI, resource type, communities, and CERN fields such as experiment, accelerator or department. You don't need to specify which field a word is in. The words can come from different parts of the record. For example, `thesis Smith` finds theses with Smith as an author, and `CERN Education` finds records of a community with that name.

You can also paste a DOI or a report number as it is, for example `10.17181/CERN.ABCD.1234` or `CERN-THESIS-2021-078`.

To find records that contain any of the words, use `OR`, for example `illuminating OR light`. In `open science OR data`, the record must contain `open`, together with either `science` or `data`.

<figure markdown>
![Search results for a query using OR](images/or-search-results.png)
  <figcaption>Example result for `illuminating OR light`.</figcaption>
</figure>

You can also put `+` before a word to require it, for example `+open +science`.

If you want to exclude a word, use either `-` or `NOT`.

Examples:

- `-open +science`
- `NOT open AND science`

<figure markdown>
![Search results for a query using NOT](images/not-search-results.png)
  <figcaption>Example result for `illuminating NOT light`.</figcaption>
</figure>

### Search for an exact phrase

Use quotation marks when you know the exact wording of a title, name, or expression and want CDS to search for that exact phrase.

<figure markdown>
![Search results for an exact phrase query](images/exact-phrase-search-results.png)
  <figcaption>Example result for `"Illuminating Light"`.</figcaption>
</figure>

### Search in a specific field

You can search in a specific field by writing the field name, followed by a colon, followed by your search term.

<figure markdown>
![Search results for a field-specific query](images/field-search-title-results.png){ width="700" }
  <figcaption>Example result for `title:illuminating`.</figcaption>
</figure>

Examples:

| Search | What it does |
| --- | --- |
| `title:open` | searches for `open` in the title |
| `title:"open science"` | searches for the exact phrase in the title |
| `creator:"ATLAS Collaboration"` | searches for a creator name |
| `publisher:CERN` | searches for the publisher |
| `description:policy` | searches in the description |
| `language:en` | searches for records in English |
| `publication_date:2024-01-01` | searches for a specific publication date |
| `contributor:Smith` | searches for a contributor name |
| `affiliation:CERN` | searches for a creator affiliation |
| `subject:"particle physics"` | searches in the subjects |
| `type:thesis` | searches for a [resource type](../glossary.md#resource-type) by name |
| `resource_type.id:publication-dissertation` | searches for a resource type by its identifier |
| `community:"CERN Research"` | searches for records in a community, by community name |
| `community.id:cern-research` | searches for records in a community, by the community identifier shown in its address |
| `doi:10.17181/example-doi` | searches for a [DOI](../glossary.md#doi) |
| `cds:12345` | searches for a CDS identifier |
| `aleph:000725622CER` | searches for an Aleph identifier |
| `cdsrn:CERN-THESIS-2021-078` | searches for a CDS [report number](../glossary.md#report-number) (`report_number:` also works) |
| `apprn:CERN-EP-2026-001` | searches for an approval report number |
| `identifier:CERN-THESIS-2021-078` | searches all identifiers of a record |
| `inspire:1296353` | searches for a related INSPIRE record (`inis:`, `indico:`, `edms:`, `hal:` and `archive:` work the same way) |
| `experiment:ATLAS` | searches for an experiment |
| `accelerator:LHC` | searches for an accelerator |
| `beam:H8` | searches for a beam |
| `department:EP` | searches for a department |
| `programme:"Doctoral Student"` | searches for a programme |
| `committee:SPSC` | searches for a committee |
| `project:HL-LHC` | searches for a project |
| `study:FCC` | searches for a study |
| `facility:HiRadMat` | searches for a facility |
| `meeting:"LEMON weekly meeting"` | searches for a meeting by its title |

Most field names also work in the plural, for example `experiments:ATLAS`. For experiments, accelerators, beams, departments, programmes and committees, add `.id` to search by the identifier instead of the name, for example `experiment.id:atlas`.

!!! tip "Missing a search shortcut?"
    If you often search for a kind of information that has no field name in this list, or a search does not find a record you expect, [open a request with CDS Support](https://cern.service-now.com/service-portal?id=service_element&name=CDS-Service). Include the search you typed, a link to the record you expected to find, and where the information appears in that record.

### Combine different query types

You can combine simple terms, exact phrases, and field searches in the same query.

Examples:

- `title:"open science" AND creator:CERN`
- `title:(open science)`
- `+title:"open science" -description:policy`

Use parentheses when you want every word to match inside the same field.

<figure markdown>
![Search results for a combined query](images/combined-query-results.png)
  <figcaption>Example result for `creator:user AND title:"illuminating light"`.</figcaption>
</figure>

### Search by date range

Use a range query when you want records from a specific period or date interval.

Examples:

- `publication_date:[2017 TO 2018]`
- `publication_date:[2017-01-01 TO 2017-12-31}`
- `publication_date:{* TO 2017-01-01}`
- `publication_date:[2017-01-01 TO *]`

<figure markdown>
![Search results for a date range query](images/date-range-search-results.png)
  <figcaption>Example result for `publication_date:[2017 TO 2018]`.</figcaption>
</figure>

Rules to remember:

- `TO` must be written in capital letters.
- Square brackets `[]` mean the start or end value is included in the range.
- Curly brackets `{}` mean the start or end value is not included in the range.
- Mixed brackets such as `[}` let you include the start value and exclude the end value.
- You can use `*` for an open-ended range.

### Search for missing values

You can search for records that have, or do not have, a value in a field.

Examples:

- `_exists_:metadata.creators`
- `NOT _exists_:metadata.additional_titles`

### Other supported advanced syntax

CDS also supports several more advanced query types:

<ul>
  <li>
    <strong>Regular expressions</strong>: <code>pids.doi.identifier:/10\.5281.*/</code>
    Use this when you want to match a pattern instead of one exact value. For example, this can help if you want to find records whose DOI starts with the same prefix.
    <ul>
      <li>Example: to search for records with a CERN DOI prefix, use <code>pids.doi.identifier:/10\.17181\/.*/</code></li>
    </ul>
  </li>
  <li>
    <strong>Fuzzy search</strong>: <code>oepn~</code>
    Use this when you want CDS to look for a word that is close to your search term. This can help if you are not sure about the spelling or if a word may contain a typo.
    <ul>
      <li>Example: <code>quantm~</code> can help find results for <code>quantum</code>.</li>
    </ul>
  </li>
  <li>
    <strong>Proximity search</strong>: <code>"open science"~5</code>
    Use this when you want CDS to find words that appear close to each other, but not necessarily as one exact phrase. This can help when you remember the important words but not their exact order.
    <ul>
      <li>Example: <code>"large collider"~3</code> can help find results where the words appear near each other.</li>
    </ul>
  </li>
  <li>
    <strong>Wildcards</strong>: <code>ope? scien*</code>
    Use this when you want to match small variations of a word. For example, wildcards can help if you want to search for singular and plural forms, or several words with the same beginning.
    <ul>
      <li>Example: <code>physic*</code> can match words like <code>physics</code> or <code>physicist</code>.</li>
    </ul>
  </li>
  <li>
    <strong>Boosting</strong>: <code>title:"open science"^5 description:"open science"</code>
    Use this when you want one part of the query to matter more than another. For example, you might want matches in the title to rank higher than matches in the description.
    <ul>
      <li>Example: <code>title:"machine learning"^5 description:"machine learning"</code> gives more weight to title matches.</li>
    </ul>
  </li>
</ul>

!!! tip
    Wildcard and regular expression searches can be powerful, but they can also be slower and harder to read. Use them only when a simpler query is not enough.
