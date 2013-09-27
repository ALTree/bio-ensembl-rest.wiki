### assembly_info(species, opts)
**Desc**: Returns information about the current available assemblies in this given species

**Ensembl doc**: http://beta.rest.ensembl.org/documentation/info/assembly_info

**ruby response returns**: ruby `hash` filled with data

**Example**: 
```ruby
Information.assembly_info 'homo_sapiens'
```

***

### assembly_info_region(species, region, opts)
**Desc**: Returns information about the given toplevel sequence region given to this endpoint

**Ensembl doc**: http://beta.rest.ensembl.org/documentation/info/assembly_stats

**ruby response returns**: ruby `hash` filled with data

**Example**:
```ruby
Information.assembly_info_region 'homo_sapiens', 'X',
  response: 'xml'
```

***

### info_analysis(species, opts)
**Desc**: Lists the available analyses by logic name and the database type those logic names are found in.

**Ensembl doc**: http://beta.rest.ensembl.org/documentation/info/analysis

**ruby response returns**: ruby `hash` filled with data

***

### info_biotypes(species, opts)
**Desc**: Lists all available biotypes for the given species.

**Ensembl doc**: http://beta.rest.ensembl.org/documentation/info/biotypes

**ruby response returns**: ruby `hash` filled with data

***

### info_compara_methods(opts)
**Desc**: Returns the method types available for this compara database.

**Ensembl doc**: http://beta.rest.ensembl.org/documentation/info/compara_methods

**ruby response returns**: ruby `hash` filled with data

***

### info_compara_species_sets_method(method, opts)
**Desc**: Returns the all the species sets linked to this method.

**Ensembl doc**: http://beta.rest.ensembl.org/documentation/info/compara_species_sets

**ruby response returns**: ruby `hash` filled with data

***

### info_comparas(opts)
**Desc**: Lists all available comparative genomics databases and their data release

**Ensembl doc**: http://beta.rest.ensembl.org/documentation/info/comparas

**ruby response returns**: ruby `hash` filled with data

**Example**:
```ruby
Information.info_comparas
```

***

### info_data(opts)
**Desc**: Shows the data releases available on this REST server

**Ensembl doc**: http://beta.rest.ensembl.org/documentation/info/data

**ruby response returns**: ruby `hash` filled with data

**Example**:
```ruby
Information.info_data response: 'ruby'
```

***

### info_ping(opts)
**Desc**: Pings the first available DBAdaptor to see if the service is still active

**Ensembl doc**: http://beta.rest.ensembl.org/documentation/info/ping

**ruby response returns**: ruby `hash` filled with data

**Example**:
```ruby
Information.info_ping
```

***

### info_rest(opts)
**Desc**: Shows the current version of the REST API

**Ensembl doc**: http://beta.rest.ensembl.org/documentation/info/rest

**ruby response returns**: ruby `hash` filled with data

**Example**:
```ruby
Information.info_rest
```

***

### info_software(opts)
**Desc**: Shows the current version of the Ensembl API

**Ensembl doc**: http://beta.rest.ensembl.org/documentation/info/software

**ruby response returns**: ruby `hash` filled with data

**Example**:
```ruby
Information.info_software
```

***

### info_species(opts)
**Desc**: Lists all available species, their aliases, available adaptor groups and data release

**Ensembl doc**: http://beta.rest.ensembl.org/documentation/info/species

**ruby response returns**: ruby `hash` filled with data

**Example**:
```ruby
Information.info_species response: 'json'
```