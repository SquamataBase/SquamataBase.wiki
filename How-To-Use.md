## Contents

1. [A primer on modules and models](#primer)
2. [The Glossary module](#glossary-module)
3. [The Taxonomy module](#taxonomy-module)
4. [The Specimen module](#specimen-module)
5. [The FoodRecord module](#foodrecord-module)
6. [The Bibliography module](#bibliography-module)
7. [The Geography module](#geography-module)

## Primer
A _module_ is a collection of _models_. A model has _attributes_ that contain data. We can create multiple models to separate different types of data, and data in one model can reference data in another. A model _object_ is a particular instance of the model. To make a spreadsheet analogy: the spreadsheet is the model, the columns are the model attributes, and the rows are the model objects.

We access SquamataBase modules and models from Python first by typing 
```bash
squamatabase
``` 
in a Terminal window, which launches the Python shell, and then by using the general syntax
```python
from SquamataBase.[module name].models import [model name]
```

## Glossary module
SquamataBase uses controlled terms for important data attributes whenever possible. These terms are bundled together in a `Glossary` module that contains an `OntologyCollection` model and an `OntologyTerm` model. The `OntologyCollection` model separates controlled terms into logical categories and each controlled term, an `OntologyTerm` object, belongs to such a collection. 

Each `OntologyCollection` object has:
- `id`  
A unique integer id.
- `collection_name`  
A name that describes terms in the collection.

And each `OntologyTerm` object has:
- `id`  
A unique integer id.
- `collection`  
A reference to the `OntologyCollection` that the term belongs to.
- `term`  
The actual term.
- `definition`  
The definition of the term.
- `parent`  
If applicable, a reference to another `OntologyTerm` object that encapsulates the current object. For example, a habitat term like "arid shrubland" could be grouped under a more generic habitat term like "terrestrial".

Different `OntologyTerm` objects can be related in potentially complex ways. Therefore, we define an `OntologyRelationship` model whose objects have:
- `id`  
A unique integer id.
- `relationship_name`  
A descriptive name that describes the relationship.
- `definition`  
A definition of the relationship.

And an `OntologyHasRelationship` model to describe relationships between terms. Relationships between terms are directed: that is, there is a relationship _from_ term "A" _to_ term "B". Such a relationship does not imply the converse relationship. An `OntologyHasRelationship` object has:
- `id`  
A unique integer id.
- `ontology_from`  
A reference to the `OntologyTerm` object that begins the relationship.
- `ontology_to`  
A reference to the `OntologyTerm` object that ends the relationship.
- `relationship`  
A reference to the `OntologyRelationship` object describing the relationship between the two terms.

Currently, the ontologies in SquamataBase are very simple and don't really make use of relationships.

Below, in the descriptions of other models, whenever a data attribute references a controlled term it will have a flag that looks like: `controlled term:[collection name]`

## Taxonomy module
The taxonomy used in SquamataBase is derived from the [Catalogue of Life](http://catalogueoflife.org/col). 
The `Taxonomy` module contains the `Taxon` model. Each `Taxon` object has the following attributes:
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
- `author`  
The authority that described the taxon

Here is an example of how it can be used.

```python
from SquamataBase.Taxonomy.models import Taxon
# find a specific taxon. use the get method because it returns a single result
x = Taxon.objects.get(scientific_name='Colubridae')
# is it the taxon we wanted?
x.scientific_name
# find all taxa that descend from Colubridae
colubrids = Taxon.objects.get(scientific_name='Colubridae').descendants
# note that colubrids is an iterable (called a QuerySet) and therefore has a length
len(colubrids)
# here is an invalid name. use the filter method because it returns multiple results
taxa = Taxon.objects.filter(scientific_name='Masticophis flagellum')
# what valid taxa were formerly known by this name?
for taxon in taxa:
    print(taxon.accepted_name, taxon.author)
```

The point of having a taxonomy module is to provide an authoritative reference against which we can resolve the identities of specimens that underly the natural history observations stored in SquamataBase.

## Specimen module
In the context of the SquamataBase data model, a "specimen" is a collection of biological organisms. It is not synonymous with the notion of an individual organism. In SquamataBase terminology, an individual organism is a "specimen" with a count of 1.

Each `Specimen` object has the following attributes:
- `id`  
An integer that uniquely identifies the specimen.
- `taxon`  
The taxon that the specimen belongs to. This attribute references a `Taxon` object.
- `verbatim_name`  
The verbatim taxon identification as reported in the original reference ([discussed below](#bibliography-module)).
- `ambiguous`  
A boolean flag that indicates whether or not the original identification of the specimen was uncertain.  
- `count`  
The number of individual organisms comprising the specimen.
- `lifestage` <sub><sup>(controlled term:life_stages)</sup></sub>  
The lifestage of the individual(s) comprising the specimen.
- `sex` <sub><sup>(controlled term:sexes)</sup></sub>  
The sex of the individual(s) comprising the specimen.
- `anatomical_part` <sub><sup>(controlled term:organism_components)</sup></sub>  
The component of the individual(s) comprising the specimen (e.g. whole body, skeletal remains, scat).
- `mass`  
The mass of the individual(s) comprising the specimen.
- `mass_unit` <sub><sup>(controlled term:measurement_units)</sup></sub>  
The unit of measurement for `mass`.
- `volume`  
The volume of the individual(s) comprising the specimen.
- `volume_unit` <sub><sup>(controlled term:measurement_units)</sup></sub>   
The unit of measurement for `volume`.

Each specimen may have additional measurements or be associated with vouchers in a natural history collection. These can be accessed using the `measurements` and `vouchers` properties of each `Specimen` object. Here are some examples:

```python
from SquamataBase.Specimen.models import Specimen
# fetch an arbitrary specimen
specimen = Specimen.objects.get(id=2)
# what taxon does it belong to?
specimen.taxon
# is it a single individual?
specimen.count
# yes, how much does it weigh?
specimen.mass
# no mass, but are there other measurements?
specimen.measurements
# are there vouchers in a museum somewhere?
specimen.vouchers
```

This particular specimen has additional measurements and is represented by a voucher specimen. Because each specimen can be associated with multiple measurements and multiple vouchers, these data are actually stored in two additional models called `SpecimenMeasurement` and `SpecimenVoucher`. Both models are fairly simple.
Each `SpecimenMeasurement` object has:
- `id`  
A unique integer id.
- `specimen`  
A reference to the `Specimen` object it is associated with.
- `measurement_type` <sub><sup>(controlled term:measurement_types)</sup></sub>  
The type of measurement it represents.
- `measurement_value`  
The actual measurement.
- `measurement_unit` <sub><sup>(controlled term:measurement_units)</sup></sub>  
The units of measurement.
- `verbatim_value`  
The measurement value as reported in the original data source.

And each `SpecimenVoucher` object has:
- `id`  
A unique integer id.
- `specimen`  
A reference to the `Specimen` object it is associated with.
- `voucher`  
A reference to the `Voucher` object it is associated with.

The rationale for making a separate `Voucher` model is that multiple physical specimens are sometimes stored together under a single voucher number. Each `Voucher` object has:
- `id`  
A unique integer id.
- `museum`  
A reference to a `Museum`.
- `catalog_number`  
The accession code that uniquely identifies the voucher in the museum collection. 
- `field_number`  
The code assigned to the voucher by the collector before it was officially accessioned in the museum collection.

And finally a `Museum` object has:
- `id`  
A unique integer id.  
- `museum_name`  
A name.
- `museum_abbr`  
An abbreviation
- `address`  
An address. 

`Specimen` objects don't have a lot of context by themselves. Instead, we are typically interested in the natural history observations recorded for specimens. That brings us to the "food record" module.

## FoodRecord module
A "food record" is a predator-prey interaction between specimens. Each `FoodRecord` object consists of:
- `id`  
A unique integer id.
- `predator`  
A reference to a `Specimen` doing the eating.
- `prey`  
A reference to a `Specimen` being eaten.
- `ref`  
A reference to the `Ref` object (the literature source) where the observation was first reported.
- `basis` <sub><sup>(controlled term:observation_methods)</sup></sub>    
The evidence used to support the observation (e.g. dissection of a museum voucher specimen).
- `context` <sub><sup>(controlled term:observation_contexts)</sup></sub>  
Whether the observation was directly observed or inferred from evidence after the fact.
- `conditions` <sub><sup>(controlled term:predation_contexts)</sup></sub>  
Whether the observation took place under natural or captive conditions.
- `outcome` <sub><sup>(controlled term:predation_outcomes)</sup></sub>  
The outcome of the predator-prey interaction (e.g. was the prey eaten or did it manage to escape?).
- `ingestion_direction` <sub><sup>(controlled term:ingestion_orientations)</sup></sub>  
The orientation in which the prey was eaten (e.g. headfirst).
- `locality`  
A reference to the `Locality` where the predation event occurred.
- `event_date`  
The date the predation took place.
- `start_time`  
The time predation began.
- `end_time`  
The time predation ended.
- `habitat` <sub><sup>(controlled term:habitats)</sup></sub>  
The foraging habitat where predation occurred (e.g. terrestrial).
- `verbatim_habitat`  
The actual (usually more detailed) habitat description provided in the original reference.
- `prey_capture_mode` <sub><sup>(controlled term:prey_capture_modes)</sup></sub>  
The manner in which the predator captured the prey (e.g. ambush).
- `prey_handle_mode` <sub><sup>(controlled term:prey_handle_modes)</sup></sub>  
The manner in which the predator subdued the prey after capture (e.g. constriction).
- `remarks`  
Additional notes recorded by the researcher who entered the observation into the database.

Here is an example where we filter food records to contain only those observations where colubrid snakes are predators
```python
from SquamataBase.Taxonomy.models import Taxon
from SquamataBase.FoodRecord.models import FoodRecord
# find a specific taxon.
x = Taxon.objects.get(scientific_name='Colubridae')
# find all taxa that descend from Colubridae
colubrids = Taxon.objects.get(scientific_name='Colubridae').descendants
# find all food records where the predator is a colubrid
food_recs = FoodRecord.objects.filter(predator__taxon__in=colubrids)
```

All food records in SquamataBase are associated with a publication. These are stored as references in the `Bibliography` module.

## Bibliography module 
Every food record in SquamataBase originates from an observation published in the primary literature. The purpose of the `Bibliography` module is to maintain a bibliography of these sources. Each `FoodRecord` object maintains a reference to a literature source, stored in a model object called `Ref`.

A `Ref` object has only two attributes:
- `id`  
A unique integer id.
- `ref_type` <sub><sup>(controlled term:publication_types)</sup></sub>  
A reference that is used to dispatch to either a `JournalArticle`, `Book`, or `BookChapter` object.

These separate models contain (undocumented) citation fields that are unique to their respective publication types.

## Geography module
Food records in SquamataBase are frequently linked to geographic localities. The `Geography` module contains models that store spatial attributes and enforce spatial validity of food record occurrences.

The most relevant model objects are `Locality` objects, which each `FoodRecord` references. A `Locality` object
has the following attributes:
- `id`  
A unique integer id.
- `adm0`  
The country where the locality occurs. This is a reference to an `AdmUnit` object which stores official administrative names from geonames.org.
- `adm1`  
The state (province, department, etc.) where the locality occurs. This is a reference to an `AdmUnit` object which stores official administrative names from geonames.org.
- `adm2`  
The county (municipality, etc.) where the locality occurs. This is a reference to an `AdmUnit` object which stores official administrative names from geonames.org.
- `named_place`  
An official place name such as a national park or town.
- `dirtmap`  
A mud map such as "5 miles ESE of Animas on route 9".
- `verbatim_coordinates`  
Geographic coordinates reported in the original publication.
- `verbatim_srid`  
Geographic datum that the verbatim coordinates are based off of.
- `point`  
Standardized geographic coordinates in decimal degrees using the WGS84 datum. This field is populated automatically.
- `elevation_start`  
Minimum elevation at the locality.
- `elevation_end`  
Maximum elevation at the locality.
- `elevation_unit` <sub><sup>(controlled term:meaurement_units)</sup></sub>  
Elevation measurement unit.
- `verbatim_elevation`  
Elevation as reported in the original publication.

Note that by default a `Locality` object will not be saved if the geographic coordinates do fall within the administrative boundaries where the locality is listed as occurring. This behavior can be changed by modifying the `settings_local.py` file and changing the line that reads
```python
VALIDATE_COORDINATES = True
```
to
```python
VALIDATE_COORDINATES = False
```