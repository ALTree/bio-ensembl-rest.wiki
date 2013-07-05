### genetree_id(id, opts)
**Desc**: Retrieves Gene Tree dumps for a given Gene Tree stable identifier.

**Ensembl doc**: http://beta.rest.ensembl.org/documentation/info/genetree

**ruby response returns**:  `Bio::PhyloXML::Parser` object

**Example**:
```ruby
ComparativeGenomics.genetree_id 'ENSGT00390000003602',   # Ensembl GeneTree ID
  aligned: true                                          # ask for aligned sequences
```

***

### genetree_member_id(id, opts)
**Desc**: Retrieves the Gene Tree that contains the given stable identifier.

**Ensembl doc**: beta.rest.ensembl.org/documentation/info/genetree_member_id

**ruby response returns**: `Bio::PhyloXML::Parser` object

**Example**:
```ruby
ComparativeGenomics.genetree_member_id 'ENSG00000157764'   # Ensembl Gene ID
```
***

### genetree_member_symbol(species, symbol, opts)
**Desc**: Retrieves a Gene Tree containing the Gene identified by the given symbol.

**Ensembl doc**: http://beta.rest.ensembl.org/documentation/info/genetree_member_symbol

**ruby response returns**: `Bio::PhyloXML::Parser` object

**Example**:
```ruby
ComparativeGenomics.genetree_member_symbol 'human', 'BRCA2'  # species and gene symbol
```

***

### homology_id(id, opts)
**Desc**: Retrieves homology information by ensembl gene id

**Ensembl doc**: beta.rest.ensembl.org/documentation/info/homology_ensemblgene

**ruby response returns**: ruby `hash` with homology information

**Example**:
```ruby

```

***

### homology_symbol(species, symbol, opts)
**Desc**:

**Ensembl doc**: 

**ruby response returns**: 

**Example**:
```ruby

```

