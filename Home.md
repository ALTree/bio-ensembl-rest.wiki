A Ruby library for the RESTful Ensembl API.

### Usage

Each of the endpoint groups listed in the Ensembl REST [documentation](http://beta.rest.ensembl.org/) has its own ruby module with the same name (except for Ontologies and Taxonomy, wich is split in two modules).

To make a request to an endpoint, use the appropriate method in the relative module; modules and methods are listed below. For example, to access the `sequence/region/:species/:region ` endpoint in the Sequence group, use the `sequence_region` method in the `Sequence` module:

```ruby
require 'bio-ensembl-rest'
include EnsemblRest

EnsemblRest.connect_db # connect to database
puts Sequence.sequence_region 'Homo sapiens', 'X:1000000..1000025:1'

# GAAACAGCTACTTGGAAGGCTGAAGC
```

### Modules list

 * Comparative Genomics
 * Cross Reference
 * Features
 * Information
 * Lookup
 * Mapping
 * Ontologies
 * Taxonomy
 * [Sequence](https://github.com/ALTree/bio-ensembl-rest/wiki/Sequence)
 * Variation