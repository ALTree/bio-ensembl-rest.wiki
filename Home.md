A Ruby library for the RESTful Ensembl API.

## Usage

Each of the endpoint groups listed in the Ensembl REST [documentation](http://beta.rest.ensembl.org/) has its own ruby module with the same name (except for Ontologies and Taxonomy, wich is split in two modules).

To make a request to an endpoint, use the appropriate method in the relative module; a full list of modules and methods is [here](https://github.com/ALTree/bio-ensembl-rest/wiki/modules-and-methods-list). For example, to access the `sequence/region/:species/:region ` endpoint in the Sequence group, use the `sequence_region` method in the `Sequence` module:

```ruby
require 'bio-ensembl-rest'
include EnsemblRest

EnsemblRest.connect_db # connect to database
puts Sequence.sequence_region 'Homo sapiens', 'X:1000000..1000025:1'

# GAAACAGCTACTTGGAAGGCTGAAGC
```

### Supported parameters

The required parameters for each methods are listed in the modules documentation ([list](https://github.com/ALTree/bio-ensembl-rest/wiki/modules-and-methods-list)); optional parameters has to be be passed as a ruby hash object filled with `parameter => 'value'` couples. The keys name (string or symbol) must be spelled exactly as the paramtere name listed in the [official REST doc](http://beta.rest.ensembl.org/).

Example:
```ruby
Sequence.sequence_region 'human', 'X:1000000..1000050:1',
  format: 'json',
  expand_3prime: 10,
  expand_5prime: 10,
  mask: 'soft'
```
but this is fine, too:
```ruby
opts = {'response' => 'json', 'expand_3prime' => 10, 'expand_5prime' => 10, 'mask' => 'soft'}
Sequence.sequence_region 'human', 'X:1000000..1000050:1', opts
```


### Supported return type

The return type of the query can be specified using the `:reponse` optional parameter. For example:

```ruby
Sequence.sequence_id 'ENSG00000228985', response: 'json'
```
returns
```json
{
  "desc":"chromosome:GRCh37:14:22918105:22918117:1",
  "id":"ENSG00000228985",
  "seq":"ACTGGGGGATACG",
  "molecule":"dna"
}
```

A query with `response: ruby` return a suitable ruby object. The supported formats are listed [here](https://github.com/ALTree/bio-ensembl-rest/wiki/supported-formats).

## Tests
bio-ensembl-rest come with a suite of unit test. To run them:

clone the git repo:
```sh
git://github.com/ALTree/bio-ensembl-rest
```
and run `rake` from the main folder (the default job is set as `:test`)
```sh
rake
```
