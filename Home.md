A Ruby library for the RESTful Ensembl API.

## Usage

Each of the endpoint group listed in the Ensembl REST [documentation](http://beta.rest.ensembl.org/) has its own ruby module with the same name (except for Ontologies and Taxonomy, wich is split in two modules).

**A full list of modules and methods, with documentation, is available [here](https://github.com/ALTree/bio-ensembl-rest/wiki/modules-and-methods-list)**.

To make a request to an endpoint, use the appropriate method in the relative module. For example, to access the `sequence/region/:species/:region ` endpoint in the Sequence group, use the `sequence_region` method in the `Sequence` module:

```ruby
require 'ensembl-rest'
include EnsemblRest

EnsemblRest.connect_db # connect to database
puts Sequence.sequence_region 'Homo sapiens', 'X:1000000..1000025:1'

# GAAACAGCTACTTGGAAGGCTGAAGC
```

### Supported parameters

Required parameters for each methods are listed in the modules documentation; optional parameters have to be be passed in a ruby hash object filled with `parameter => 'value'` couples. The keys (string or symbol) must be spelled exactly as the parameter name listed in the [official REST doc](http://beta.rest.ensembl.org/).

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
and
```ruby
Sequence.sequence_id 'ENSG00000228985', response: 'xml'
```
returns
```xml
<opt>
  <data id="ENSG00000228985" desc="chromosome:GRCh37:14:22918105:22918117:1" molecule="dna" seq="ACTGGGGGATACG" />
</opt>
```

A query with `response: ruby` return a suitable ruby object. The supported formats are listed [here](https://github.com/ALTree/bio-ensembl-rest/wiki/supported-formats).

## Tests
ensembl-rest come with a suite of unit test. To run them:

clone the git repo:
```sh
git://github.com/ALTree/ensembl-rest
```
and run `rake` from the main folder (the default job is set as `:test`)
```sh
rake
```
