### alignment_block(species, region, opts)
**Desc**: Retrieves genomic alignments as separate blocks based on its location

**Ensembl doc**: http://beta.rest.ensembl.org/documentation/info/genomic_alignment_block_region

**ruby response returns**:  `hash` object

***

### alignment_slice(species, region, opts)
**Desc**: Retrieves genomic alignments as a single slice based on its location

**Ensembl doc**: http://beta.rest.ensembl.org/documentation/info/genomic_alignment_slice_region

**ruby response returns**:  `hash` object

***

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

**Ensembl doc**: http://beta.rest.ensembl.org/documentation/info/genetree_member_id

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

**Ensembl doc**: http://beta.rest.ensembl.org/documentation/info/homology_ensemblgene

**ruby response returns**: array of dynamically created `Homology` objects. Use `bio_methods` on Homology object to retrieve a list the attributes accessors.

**Example**:
```ruby
arr = ComparativeGenomics.homology_id 'ENSG00000157764', response: 'ruby'
hom1 = arr.first                        # pick the first Homology object
p hom1.bio_methods                      # [:source, :dn_ds, :target, :subtype, :type]
puts hom1.type                          # "other_paralog"
puts hom1.subtype                       # "Bilateria"
```

***

### homology_symbol(species, symbol, opts)
**Desc**: Retrieves homology information by symbol

**Ensembl doc**: http://beta.rest.ensembl.org/documentation/info/homology_symbol

**ruby response returns**: array of dynamically created `Homology` objects. Use `bio_methods` on Homology object to retrieve a list the attributes accessors.

**Example**:
```ruby
ComparativeGenomics.homology_symbol 'Homo sapiens', 'BRCA2'
```

