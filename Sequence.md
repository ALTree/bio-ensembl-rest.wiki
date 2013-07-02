* sequence_id(id, opts)
* sequence_region(species, region, opts)

### sequence_id(id, opts)

**Desc:** Query for multiple types of Sequence by its Ensembl stable identifier.

**Ensembl doc**: http://beta.rest.ensembl.org/documentation/info/sequence_id

**ruby response returns**: Bio::Sequence object

**Examples**:

```ruby
=> Sequence.sequence_id 'ENSVPAG00000001567'

ATGCGCACAGCTA..
```

```ruby
=> Sequence.sequence_id 'ENSVPAG00000001567', 
     expand_5prime: 5 # expand upstream by 5 basepairs

GACGCATGCGCACAGCTA...
```

```ruby
=> Sequence.sequence_id 'ENSVPAG00000001567', 
     response: 'fasta' # return fasta string

>ENSVPAG00000001567 genescaffold:vicPac1:GeneScaffold_2367:450:3007:-1
ATGCGCACAGCTAACGTCTCGGTCGACTCTCCTCCCGGACAGAGACGCGGATTGGACCCG
AGGGCAGGGAATGATGGGTAACGGGACCGGCGGCATCCCCCCCAGACGGACTAGTAGGGG...
```

```ruby
=> seq = Sequence.sequence_id 'ENSVPAG00000001567', 
        response: 'ruby' # ask for a ruby object
=> seq.class

Bio::Sequence
```

### sequence_region(species, region, opts)

**Desc:** Query for a region of genomic sequence based on its location.

**Ensembl doc**: http://beta.rest.ensembl.org/documentation/info/sequence_region

**ruby response returns**: Bio::Sequence object

**Examples**:

```ruby
=> Sequence.sequence_region 'human', 'X:1000000..1000025:1'

GAAACAGCTACTTGGAAGGCTGAAGC
```