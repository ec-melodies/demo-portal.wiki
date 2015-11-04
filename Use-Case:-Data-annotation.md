Implementation: [#3](../issues/3)

## Summary

Not all information about datasets is known to the data producer. Lots of valuable information can be provided by users, after a dataset is published. This information can include:
 * Statements about data quality and fitness for purpose (e.g. "Errors in SST are found to be higher near coastlines")
 * Links to publications and other resources (web pages, blogs) about the data
 * Information about "significant events" (e.g. hurricanes, volcanic eruptions, changes to processing procedures) that might have an impact on the data

In the MELODIES demo portal, it would be useful to enable the user to display (and perhaps create) such annotations.

## Detailed Description

A typical use case would involve:
 1. User logs on to MELODIES demo portal
 2. User selects a dataset
 3. In addition to dataset metadata, the user is provided with access to the annotations supplied by other users. These annotations may be sorted in some way by type (e.g. free-text comment, publication)

Other use cases might be:
 1. Use of the MELODIES portal to *create* annotations
 2. Discovering and creating annotations at the sub-dataset level (i.e. "fine-grained" annotations)

Much of the technology to enable this was created in the [CHARMe project](http://www.charme.org.uk), which used the [W3C Open Annotation](http://www.openannotation.org) vocabulary to represent annotations. A server to hold these annotations is already running at STFC, and we can connect to it.

## Some issues

 1. Users need to create accounts on CHARMe before they can generate annotations
 2. The ability to use geospatially-linked annotations is not fully functional in the current CHARMe system. We may have to enhance the CHARMe server through the use of a geospatial triplestore like Strabon.
 3. The NASA [EONet system](http://eonet.sci.gsfc.nasa.gov/) could be useful here, to provide a database of natural events. Can we use this?

## What's the "Linked Data" story?

Linked Data is central to this use case. Datasets need unique, publicly resolvable identifiers (like DOIs) in order to enable users to make statements about them. An RDF model provides a natural fit to represent the wide variety of possible annotations, although this variety can make querying the database of annotations more complex.