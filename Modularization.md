Assuming we can always produce stable XSD outputs from metaschema sources, the schema modularization question affects us only internally. Only if others are writing or modifying metaschemas, do they need to understand the mechanism we decide for metaschema modularity. So how to modularize metaschemas can be decoupled from maintenance of catalog and profile schemas.

The question of modularity is actually not the same question as to whether / how users can extend OSCAL. To write a new metaschema implicitly means to write a new kind of OSCAL not just to "add in" to an old one. (Of course this is true of other metaschema techs as well, for example there is nothing to say an ODD-defined schema should be TEI like at all.) However, the two questions -- modularization and extensibility -- are naturally tied together for practical purposes.

Yet we have the question of schema modularity for our own development even if users of metaschema do not themselves have a formally endorsed mechanism for schema extension.

So, on the extensibility question, my recommendation is anyone is free to use XSD to extend / wrap / modify / layer over the OSCAL schemas, is free to do so; and the same on the JSON side - which doesn't mean we need to support an extensibility mechanism (over and above Schematron, declarations mechanism etc) from within OSCAL.

The question of whether to support (even nominally) a "bucket-of-ANY" element, even nominally, is again orthogonal to these - but again it's another approach.

Another option: to recommending using a different tag set (DITA?) for the problem, then map into OSCAL. You get all the power of OSCAL at the boundary, while (as always) you can do what you need, inside.

So:
 * recommend extension by restriction ('creative adaptation') not accretion (add new stuff)
 * Provide an ANY bucket only in a loose version
 * Assume transformations are easy, not difficult; what is difficult is design, analysis, fitness to business process, communication, setting expectations
    * among other things, this means OSCAL could be coordinated with external vocabularies including DITA or NISO STS vocabularies - a small player may not wish to do this but a large organization with a publishing arm may see advantages to this, in other words OSCAL could be a spin-off or derivative from another system

