# Mapping Gene Association Format files to ECO

  * Permanent URL for mapping: http://purl.obolibrary.org/obo/eco/gaf-eco-mapping.txt
  * Permanent URL for derived mapping: http://purl.obolibrary.org/obo/eco/gaf-eco-mapping-derived.txt

Each document consists of a header (commented out with `#`s) followed by the set of tab-separated mappings described below.

## GAF ECO Mapping

This mapping translates evidence codes used in a GAF to a specific evidence type in ECO

Each mapping has three columns:
  1. GO evidence code (e.g. IEA)
  1. A GO_REF (found in the GAF With column) to a class identifier in ECO (http://purl.obolibrary.org/obo/eco.owl)
  1. ECO ID

If the value `Default` is in column 2 then this mapping is used when no more-specific mapping can be found.

For example an `IEA` supported by [`GO_REF:0000002`](http://www.geneontology.org/cgi-bin/references.cgi#GO_REF:0000002) maps to [`ECO:0000256`](http://purl.obolibrary.org/obo/ECO_0000256) ('match to sequence model evidence used in automatic assertion')

## GAF ECO Mapping Derived

The GAF ECO Mapping Derived file is automatically created based on the main mapping file and the hierarchical structure of ECO. All ECO terms that are descendants of a `Default` term adopt the GO_REF from that term.

The derived mapping file has three columns:
1. ECO ID
2. GO evidence code
3. Optional `Default` column

The third column is only included with the value `Default` when the ECO ID is the exact match for the GO evidence code. These are the same ECO IDs that appear with the `Default` value in the main mapping file.

## Questions, Comments, or Issues

If a derived mapping does not appear under the GO Ref that you expect it to, or if you need to request a change to the main mapping file, please [open a new issue](https://github.com/evidenceontology/evidenceontology/issues/new).
