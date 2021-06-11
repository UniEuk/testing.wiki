# UniEuk / EukMap TSV import/export Format

The TSV format is the primary format supported by the EukMap platform to import
and export taxon related information. It is also used to replace/update taxa
during the _replace_ operation.

The first line of the file must be a header describing / identifying all fields
used within the file. The first field must be titled `taxon` and include the
full taxonomic clasification of a taxon, separated by semi-colons (see below
for details). If the header line is omitted, the parser will ignore all fields
except the first field containing the taxon (and its classificatoin). All
fields except the `taxon` field are optional and any number of additional
fields may be specified.

Taxa specified in the file must be sorted alphabetically by their full
classification and taxa must not be skipped. This requires the file to include
all parents of a taxon _C_ with classification _A;B;C._ In this case the file
must incldue three lines specifying _C_ and its ancestors _B,_ with
classification _A;B_ and _A._

A line must **not** necessarily include information for all fields in which
case the field may be left empty. If a line does not contain information after
a certain field, trailing empty fields may be skipped/omitted.

The parser supports two types of fields: supported (named) fields and custom
fields. Named fields are converted to 'internal' types and may include lists.
Unless otherwise noted (see below), list items must be separated by semi-colon,
items will be support alphnumerically, and duplicate items will be ignored.

## Update / Replace Taxon


## Supported (Named) Fields

The order of supported fields is not important and will be determined
automatically by the parser based on the the field (column) headers. The `taxon`
field, however, has to be first/column field.

Full list of supported fields (in alphabetic order):
* **taxon:** Taxpath (A;B;C;name of taxon)
  The full taxonomic classification of the taxon include the taxon's name as the
  last part of classification. Taxa in the path must be separated by semi-colon
  (`;`) and trailing semi-colons are ignored by the parser, ie. no taxon without
  name will be created if the taxonomic classification ends with a semi-colon.
* **accessions:** List
  A list of accession numbers identifying INSDC sequence entries linked to a
  taxon. The parser support accession ranges of the form `ACCESSION-ACCESSION`
  which will be expanded during import. For example, the range
  `AB000123-AB000125` will be expanded into three distinct accession numbers.
  The parser also support to iterate through the leading alphabetic prefix of
  the accession numbers, however the number of characters must be the same in
  both accessions, `AA99-AB01` will be expanded into three accession, while the
  range `AA99-AAA01` is not supported.
  If an accession is not identified as a range or the range format is not support
  the accession will be added a is.
* **alternative names:**
* **candidate:** true/false
  Informal flag indicating a subtree of the taxonomy needs revision. The
  candidate flag is an informal idea to help flag areas of the tree that
  require revisions / where descriptions of new taxa seem necessary at some
  point.
* **description:**
* **envo terms:**
* **locations:**
* **notes:**
* **synonyms:**
* **taxon author:**
  (single author for now)
* **taxon rank:**
* **taxon status:**
* **taxon type:**

``` C
for (ini i=0; i < 10; ++i) {
   // do something
}
```

## Custom Fields
Additionally, user may specify custom fields that are not directly supported by
the parser. These custom fields will be imported and included in a list of
properties which use the field's (column) header as identifying key. In the Web
front-end, the list of properties will be displayed as a simple list of key
value pairs included on the `Properties` tab of the taxon (meta)data display.

As for supported fields, the order of custom fields is not important and
supported fields and custom fields may be mixed.
