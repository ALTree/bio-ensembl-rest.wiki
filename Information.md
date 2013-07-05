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
info = Information.info_software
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