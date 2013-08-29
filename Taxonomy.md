### taxonomy_classification(id, opts)
**Desc**: Return the taxonomic classification of a taxon node

**Ensembl doc**: http://beta.rest.ensembl.org/documentation/info/taxonomy_classification 

**ruby response returns**: ruby `hash` filled with data

**Example**:
```ruby
Taxonomy.taxonomy_classification 'Vicugna Pacos'
```

***

### taxonomy_id(id, opts)
**Desc**: Search for a taxonomic term by its identifier or name

**Ensembl doc**: http://beta.rest.ensembl.org/documentation/info/taxonomy_id

**ruby response returns**: ruby `hash` filled with data

**Example**:
```ruby
Taxonomy.taxonomy_id 'Homo sapiens'
```
