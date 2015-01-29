## Confidence Information Ontology: design principles

### Ontology structure
The CIO is made of two branches: 
* the `confidence information statement` branch, that contains the terms to be used by annotators. 
* the `confidence information element` branch, that contains terms representing the intrinsic properties of the CI statements. CI statements are simply pre-composed using CI elements.

#### confidence information elements
The CI elements represent the basic components allowing to build CI statements. They are of three types: 
* `confidence level` terms, representing the level of confidence that can be put in a CI statement.
* `evidence concordance` terms, allowing to capture whether there are multiple evidence lines available related to an assertion, and whether they are congruent or conflicting. 
* `evidence type concordance` terms, allowing to capture, when there are several evidence lines available related to a same assertion, whether there are of a same or different experimental or computational types.

#### confidence information statements
CI statements are composed of at most three CI elements, one of each type. Not all CI statements are associated to the three types. 
* CI statements are related to the `confidence level` terms through the relation `has confidence level`.
* CI statements are related to the `evidence concordance` terms through the relation `has evidence concordance`.
* CI statements are related to the `evidence type concordance` terms through the relation `has evidence type concordance`

When an assertion is supported by a single evidence, the related CI statement has a relation `has evidence concordance` to the `evidence concordance` term `single evidence`. It can not be associated to any `evidence type concordance` term.

When an assertion is associated to several evidence lines, the related CI statement has a relation `has evidence concordance` to one of the `evidence concordance` terms from the branch `concordance of multiple evidence lines`. It must then be associated to one `evidence type concordance` term.

CI statements that are leaves of the ontology can then be associated to a `confidence level` term, except if they have a relation `has evidence concordance` to the term `strongly conflicting`: in that case, the supported assertion is believed to need further validation, as evidence lines yield different conclusions of similar confidence.

