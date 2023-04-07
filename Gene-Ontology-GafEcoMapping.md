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

This file contains mappings of specific ECO terms to more general GO evidence codes. It is automatically generated based on the annotation property "has GO evidence code" that is attached to each ECO term. Values for "has GO evidence code" were initially populated based on equivalence mappings of ECO high level terms to GO evidence codes (from http://purl.obolibrary.org/obo/eco/gaf-eco-mapping.txt) followed by propagation of those GO evidence codes to the corresponding ECO child terms. 
Currently, this field is populated as part of the term creation and curation process. Child ECO terms may or may not be mapped to the same GO evidence code as their parents. See PMID:34986598 for more details on this system.
The lines that contain "Default" in the third column are ECO terms with equivalent mappings to GO evidence codes from http://purl.obolibrary.org/obo/eco/gaf-eco-mapping.txt.

The derived mapping file has three columns:
1. ECO ID
2. GO evidence code
3. Optional `Default` column

The third column is only included with the value `Default` when the ECO ID is the exact match for the GO evidence code. These are the same ECO IDs that appear with the `Default` value in the main mapping file.

## Questions, Comments, or Issues

If a derived mapping does not appear under the GO Ref that you expect it to, or if you need to request a change to the main mapping file, please [open a new issue](https://github.com/evidenceontology/evidenceontology/issues/new).
