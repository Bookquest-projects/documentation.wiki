This section presents the structure of the database used for the application. It provides an overview of the data model, using diagrams to help you understand how the various entities interact with each other. Additional information is also provided for entities and relationships that require it.

# Conceptual data model

![MCD](https://github.com/Bookquest-projects/documentation/blob/main/img/MCD_v1.0.png)

## Entity "work"

This entity represents the work of an author, i.e. the work on which the various editions are based.

## Entity "book"

This entity represents an edition of an author's work, i.e. a physical book (or e-book). In the case of series, the "volume_number" attribute is used to identify which volume of the series the book corresponds to.

## Relationship between "review" and "bookshelf

The relationship has been preserved with multiple cardinality to allow an easy set up of a customized bookshelf system.