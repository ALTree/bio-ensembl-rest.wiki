### feature_id(id, features, opts)

**Desc**: Uses the given identifier as a way of indicating the Slice of features required

**Ensembl doc**: http://beta.rest.ensembl.org/documentation/info/feature_id

**ruby response returns**: ruby `hash` filled with data

**Example**:
```ruby
Features.feature_id 'ENSG00000157764', %w(gene transcript exon),  # id, and array of features to retrieve
```

***

### feature_region(species, region, features, opts)

**Desc**: Retrieves multiple types of features for a given region

**Ensembl doc**: http://beta.rest.ensembl.org/documentation/info/feature_region

**ruby response returns**: ruby `hash` filled with data

**Example**:
```ruby
Features.feature_region 'human', '7:140424943-140624564', %w(gene), # species, region, array of features
  response: 'xml'
```