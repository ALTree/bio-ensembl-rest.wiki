### vep_region(id, species)
**Desc**: Fetch variant consequences

**Ensembl doc**: http://beta.rest.ensembl.org/documentation/info/vep

**ruby response returns**: ruby `hash` filled with data

**Example**:
```ruby
JSON.parse Variation.vep_id 'COSM476', 'human' 
# retrieve data for variation ID COSM476,
# restrict search for 'human' term
```

***

### vep_id(allele, region, species)
**Desc**: Fetch variant consequences based on a variation identifier

**Ensembl doc**: http://beta.rest.ensembl.org/documentation/info/vep_id

**ruby response returns**: ruby `hash` filled with data

**Example**:
```ruby
Variation.vep_region 'C', '9:22125503-22125502:1', 'human' 
# retrieve variation data for C allele,
# in region 9:22125503-22125502:1
# for 'human' species
```