### map(asm_one, asm_two, species, region, opts)
**Desc**: Convert the co-ordinates of one assembly to another.

**Ensembl doc**: http://beta.rest.ensembl.org/documentation/info/assembly_map

**ruby response returns**: ruby `hash` filled with data

**Example**:
```ruby
Mapping.map 'NCBI36', 'GRCh37', 'human', 'X:1000000..1000100:1'
# from NCBI36 version assembly to GRCh37 version assembly,
# restrict search to 'human' 
# retrieve mapping for region X:1000000..1000100:1
```

***

### map_from_cdna(id, region, opts)
**Desc**: Convert from CDNA coordinates to genomic coordinates.

**Ensembl doc**:  http://beta.rest.ensembl.org/documentation/info/assembly_cdna 

**ruby response returns**: ruby `hash` filled with data

**Example**:
```ruby
Mapping.map_from_cdna 'ENST00000288602', '100..300' 
# from CDNA coordinates to genomic,
# for entity with ID ENST00000288602,
# region 100..300
```

***

### map_from_cds(id, region, opts)
**Desc**: Convert from CDS coordinates to genomic coordinates.

**Ensembl doc**: http://beta.rest.ensembl.org/documentation/info/assembly_cds

**ruby response returns**: ruby `hash` filled with data

**Example**:
```ruby
Mapping.map_from_cds 'ENST00000288602', '1..1000'
# from CDNA coordinates to genomic,
# for entity with ID ENST00000288602,
# region 1..1000
```

***

### map_from_translation(id, region, opts)
**Desc**:  Convert from protein (translation) coordinates to genomic coordinates.

**Ensembl doc**: http://beta.rest.ensembl.org/documentation/info/assembly_translation

**ruby response returns**: ruby `hash` filled with data

**Example**:
```ruby
Mapping.map_from_translation 'ENSP00000288602', '100..300'
# from protein coordinates to genomic,
# for entity with ID ENSP00000288602,
# region 100..300
```

