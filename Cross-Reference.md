### xrefs_id(id, opts)
**Desc**: Perform lookups of Ensembl Identifiers and retrieve their external cross references in other databases.

**Ensembl doc**: http://beta.rest.ensembl.org/documentation/info/xref_id 

**ruby response returns**: ruby `hash` filled with data

**Example**:
```ruby
CrossReference.xrefs_id 'ENSG00000157764',         # ID for the resource we want external refs for
  response: 'json',                                # return json data
  external_db: 'HGNC'                              # restrict search to HGNC database
```

***

### xrefs_name(species, name, opts)
**Desc**: Performs a lookup based upon the primary accession or display label of an external reference and returning the information we hold about the entry

**Ensembl doc**: http://beta.rest.ensembl.org/documentation/info/xref_name

**ruby response returns**: ruby `hash` filled with data

**Example**:
```ruby
CrossReference.xrefs_id 'human', 'BRCA2'         # species and symbol
```

***

### xrefs_symbol(species, symbol, opts)
**Desc**: Looks up an external symbol and returns all Ensembl objects linked to it

**Ensembl doc**: http://beta.rest.ensembl.org/documentation/info/xref_external

**ruby response returns**: ruby `hash` filled with data

**Example**:
```ruby
CrossReference.xrefs_symbol 'human', 'BRCA2',      # species and symbol
  object: 'transcript'                             # restrict searches to transcript objects
```