* text
* fasta
* gff3
* json
* msgpack
* nh
* seqxml
* sereal
* phyloxml
* xml
* yaml

They are represented internally as

```ruby
    supported_formats = {
      'text' => 'text/plain',
      'fasta' => 'text/x-fasta',
      'gff3' => 'ext/x-gff3',
      'json' => 'application/json',
      'msgpack' => 'application/x-msgpack',
      'nh' => 'text/x-nh',
      'seqxml' => 'text/x-seqxml+xml', 
      'sereal' => 'application/x-sereal',
      'phyloxml' => 'text/x-phyloxml+xml',
      'xml' => 'text/xml',
      'yaml' => 'text/x-yaml'
    }
```