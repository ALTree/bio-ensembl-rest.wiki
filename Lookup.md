### lookup_id(id, opts)
**Desc**: Query for an identifier's location in the available Ensembl databases

**Ensembl doc**: http://beta.rest.ensembl.org/documentation/info/lookup

**ruby response returns**: ruby `hash` filled with data

**Example**:
```ruby
Lookup.lookup_id 'ENSG00000157764',     # ID of the entity we want to retrieve sequence for
  format: 'full'                        # returns more information than the default 'condensed'
```