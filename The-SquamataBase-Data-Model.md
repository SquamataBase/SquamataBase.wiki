SquamataBase consists of a collection of modules that manage related classes of data. Currently, there are 4 modules:

1. The ``Specimen`` module stores data on biological specimens.

    A specimen in this context is a set of individual organisms (i.e. a "specimen" is not equivalent to a single
    biological individual). 

2. The ``FoodRecord`` module stores predator-prey interactions between specimens.

3. The ``Bibliography`` module keeps track of where predator-prey observations come from.

    Records in SquamataBase are entered by individual researchers who extract observations from the published
    literature. The purpose of the Bibliography module is to keep track of these literature sources and ensure
    that each observation in SquamataBase is linked to an authoritative reference.

4. The ``Geography`` module ensures the spatial integrity of predator-prey observations.

    Nearly all food records in SquamataBase are associated with a locality. This could be a vague mention,
    such as Washtenaw County, Michigan, United States, or a specific point, such as 45.6657709°N 85.6983488°W.
    The Geography module contains a standardized set of place names, functions for converting between
    different coordinate systems, and validation constraints to ensure that geo-referenced localities fall
    within the appropriate administrative boundary.

5. The ``Glossary`` module organizes standardized terminology.
        