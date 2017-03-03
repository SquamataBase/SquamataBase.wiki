## Contents

1. [The Taxonomy module](#taxonomy-module)
2. [The Specimen module](#specimen-module)
3. [The FoodRecord module](#foodrecord-module)
4. [The Bibliography module](#bibliography-module)
5. [The Geography module](#geography-module)
6. [The Glossary module](#glossary-module)

## Taxonomy module
The taxonomy used in SquamataBase is derived from the [Catalogue of Life](http://catalogueoflife.org/col). 
The `Taxonomy` module contains the `Taxon` model. The `Taxon` model has the following attributes:
- `col_taxon_id`  
An integer that uniquely identifies the taxon.
- `col_identifier`  
An URN identifier used by the Catalogue of Life (CoL).
- `scientific_name`  
The latin name of the taxon.
- `taxon_rank`  
The Linnaean rank. CoL uses an 8-rank system: Kingdom, Phylum, Class, Order, Family, Genus, Species, Infraspecies
- `taxon_status`  
One of either "", "accepted name", or "synonym". Only taxa of rank species or infraspecies have a non-blank status.
- `parent_name_id`  
An integer that references the parent taxon in the hierarchy. 
- `accepted_name_id`  
An integer that references the currently accepted taxon if `taxon_status` is not valid.

Here is an example of how it can be used.

```python
from SquamataBase.Taxonomy.models import Taxon
# find a specific taxon
x = Taxon.objects.get(scientific_name='Colubridae')
# is it the taxon we wanted?
x.scientific_name
# find all taxa that descend from Colubridae
colubrids = Taxon.objects.get(scientific_name='Colubridae').descendants
# note that colubrids is an iterable and therefore has a length
len(colubrids)
```

The point of having a taxonomy module is to provide an authoritative reference against which we can resolve the identities of specimens that underly the natural history observations stored in SquamataBase.

## Specimen module
In the context of the SquamataBase data model, a "specimen" is a collection of biological organisms. It is not synonymous with the notion of an individual organism. In SquamataBase terminology, an individual organism is a "specimen" with a count of 1.

## FoodRecord module

## Bibliography module

## Geography module

## Glossary module