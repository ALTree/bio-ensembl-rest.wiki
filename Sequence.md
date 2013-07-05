### sequence_id(id, opts)

**Desc**: Query for multiple types of Sequence by its Ensembl stable identifier.

**Ensembl doc**: http://beta.rest.ensembl.org/documentation/info/sequence_id

**ruby response returns**: Bio::Sequence object

**Example**:
```ruby
Sequence.sequence_id 'ENST00000288602', # the ensembl stable ID to retrieve sequence for
  response: 'fasta',                    # ask for a fasta-formatted string
  type: 'cdna',                         # type of sequence to retrieve
  expand_3prime: 10                     # expand the sequence downstream by 10 basepairs 
```

### sequence_region(species, region, opts)

**Desc:** Query for a region of genomic sequence based on its location.

**Ensembl doc**: http://beta.rest.ensembl.org/documentation/info/sequence_region

**ruby response returns**: Bio::Sequence object

**Example**:
```ruby
Sequence.sequence_region 'human', 'X:1000000..1000050:1',  # species, and region to retrieve
  response: 'json'                                         # ask for a json response
```
