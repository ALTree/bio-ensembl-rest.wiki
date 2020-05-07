The following formats are supported (look for `supported_formats` in the source code):
Name|MIME type|Description
----|----|----
text | text/plain|
ruby | N/A | meta-type, see below
fasta | text/x-fasta|
gff3 | text/x-gff3|
json | application/json|
msgpack | application/x-msgpack|
nh | text/x-nh|
seqxml | text/x-seqxml+xml| 
sereal | application/x-sereal|[Serialization format](https://github.com/Sereal/Sereal)
phyloxml | text/x-phyloxml+xml|
xml | text/xml|
yaml | text/x-yaml

`ruby` is a meta-type, it returns a suitable ruby object. For example, for the Sequence module `format: ruby` prompt the return of a Bio::Sequence object from the 'bio' gem (BioRuby library).

Note that not every type is supported by every endpoints. For example, the `nh` type (Newick tree format) is used to represent trees. It's supported by the `genetree_id` endpoint, but obviously not supported by `sequence_id` or `info_ping`.

See the [Ensembl REST API](https://github.com/Ensembl/ensembl-rest/wiki/Output-formats) page for more information on what to use.