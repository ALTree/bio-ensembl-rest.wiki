
### ontology_ancestors(id, opts)
**Desc**: Find all ancestors, all terms above, belonging to a given term

**Ensembl doc**: http://beta.rest.ensembl.org/documentation/info/ontology_ancestors 

**ruby response returns**: ruby `hash` filled with data

**Example**:
```ruby
Ontologies.ontology_ancestor 'GO:0005667'       # Go identifier
```
***

### ontology_ancestors_chart(id, opts)
**Desc**: Reconstruct the entire ancestory of a term from is_a and part_of relationships.

**Ensembl doc**: http://beta.rest.ensembl.org/documentation/info/ontology_ancestors_chart

**ruby response returns**: ruby `hash` filled with data

**Example**:
```ruby
Ontologies.ontology_ancestor_chart 'GO:0005667' 
```
***

### ontology_descendents(id, opts)
**Desc**: Find all descendents, all terms below, belonging to a given term.

**Ensembl doc**: http://beta.rest.ensembl.org/documentation/info/ontology_descendents

**ruby response returns**: ruby `hash` filled with data

**Example**:
```ruby
Ontologies.ontology_descendents 'EFO:0002605'       # EFO identifier
```
***

### ontology_id(id, opts)
**Desc**: Search for an ontological term by its namespaced identifier.

**Ensembl doc**: http://beta.rest.ensembl.org/documentation/info/ontology_id

**ruby response returns**: ruby `hash` filled with data

**Example**:
```ruby
Ontologies.ontology_id 'GO:0005667',
  response: 'xml'
```
***

### ontology_name(name, opts)
**Desc**: Search for a list of ontological terms by their name and an optional ontology.

**Ensembl doc**: http://beta.rest.ensembl.org/documentation/info/ontology_name

**ruby response returns**: ruby `hash` filled with data

**Example**:
```ruby
Ontologies.ontology_name 'transcription factor complex'       # by ontology name
```
***