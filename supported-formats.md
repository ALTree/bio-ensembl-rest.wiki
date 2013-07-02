* text
* ruby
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

`ruby` is a meta-type, it returns a suitable ruby object. For example, for the Sequence module `format: ruby` prompt the return of a Bio::Sequence object from the 'bio' gem (BioRuby library).

Note that not every type is supported by every endpoints. For example, the `nh` type (Newick tree format) is used to represent trees. It's supported by the `genetree_id` endpoint, but obviously not supported by `sequence_id` or `info_ping`.