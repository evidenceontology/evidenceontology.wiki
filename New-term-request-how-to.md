# Template for requesting a new term

### Purpose of this document

**This document contains general guidelines used by ECO developers for standardizing term development.** Biocurators, ontologists, database managers, and anyone else wishing to create new ECO terms are encouraged to consider the points below. Although you are _not_ required to follow our template for new term requests, doing so will increase the likelihood and speed of your term being added to ECO.

## Points to consider regarding new term requests

1. **Succinct term name (label) in the form of evidence**, for example "microscopy evidence" or "motif discovery evidence". Most, but not all, ECO term labels have the word "evidence" at the end. Many ECO evidence types can be thought of as recorded information _derived from_ a process (e.g. performing an assay) that _has inputs_ of various components (e.g. machines, instruments, reagents, samples) and _has outputs_ of various data types (e.g. images, tables, figures). 

2. **Aristotelian definition, in the form of "B is an A that C's"**. In other words, structure definitions as: “A type of (parent term) that (description of what differentiates this term from it’s parent and siblings)”. Consider exactly what characteristics (C) make this term (B) a more specific subtype of the parent term (A). Consider also what distinguishes this term from other proposed or existing terms sharing its parent (sibling terms). 

   **Definitions should be succinct and ideally fit into one sentence**, but they should contain as much information as is required to capture the _meaning_ of the term. Additional comments, examples, or usage notes should be provided in a separate **comments** section and not merged into the definition. This will prevent unnecessarily restricting the meaning of terms so that they can only be used by a specific database (usually the term creator's database).

   [**Please help us refine ECO**: if you encounter a problem with a particular existing term label, definition, or position within the ontology, create an issue on our GitHub site. It's never a bad idea to search issues first to see if there is an existing one or a related one that you can add to or refer to.]

3. **Suggest a parent term, either existing or new**. As you are researching your term's definition, make a note of its most appropriate parent term. In general, ECO is trying to follow a single asserted inheritance hierarchy, where each term has one asserted parent, but may have additional inferred parents derived from logical axioms attached to the term. If you feel that your new term should have more than one parent, note this in your request and we can create appropriate logical axioms to allow for inferring these relationships.

4. **Provide a reference for the source of the definition.** Papers in the form of a PubMed ID are excellent references for definitions, but additional types of sources can also be used including authoritative web resources (e.g. Wikipedia), books, or individuals.

5. **Additional information can be shared.** 
 * additional references or hyperlinks
 * additional notes on scope of the term in the comments field
 * usage examples