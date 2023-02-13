
## Data source
When generating a graph-based schema for a data source. We created a resource to represent such data source. In the following table, you can see the resources used to define such a data source
| IRI                                                      | Type          | Data sources | Description                                                                                          |
|----------------------------------------------------------|---------------|--------------|------------------------------------------------------------------------------------------------------|
| http://www.essi.upc.edu/DTIM/NextiaDI/DataSource         | Class         | all          | Represent a data source                                                                               |
| http://www.w3.org/2000/01/rdf-schema#label               | Data property | all          | The name for a data source, e.g., for a data source `x.json`, you can provide a name `artworks`        |
| http://www.essi.upc.edu/DTIM/NextiaDI/DataSource/format  | Data property | all          | The format of the data source. Only available options are `CSV` and `JSON`                            |
| http://www.essi.upc.edu/DTIM/NextiaDI/DataSource/id      | Data property | all          | The id for a data source, e.g., for a data source `x_2015.json`, you can provide an id such as `2015`  |
| http://www.essi.upc.edu/DTIM/NextiaDI/DataSource/path    | Data property | JSON, CSV    | The location of the data source. It is mandatory for `CSV` and `JSON` generated schema graphs         |
| http://www.essi.upc.edu/DTIM/NextiaDI/DataSource/wrapper | Data property | all          | SQL wrapper to retrieve the content from the data source                                             |


## Representing elements of the data source

For each element in the data source, we generate a resource, which is type rdf:Property, using the following syntax: `http://www.essi.upc.edu/DTIM/NextiaDI/DataSource/Schema/` + id + ' / ' + `unique identifier for the resource`. Each resource has the following properties:

| IRI                                         | Type          | Data sources | Description                                                                                                                              |
|---------------------------------------------|---------------|--------------|------------------------------------------------------------------------------------------------------------------------------------------|
| http://www.w3.org/2000/01/rdf-schema#label  | Data property | all          | Defines how the element can be found in the data source. e.g., if a JSON key is named `full_name`, then the label should be `full_name`.  |
| http://www.w3.org/2000/01/rdf-schema#domain | Object property | all          | Defines the domain of the property. The domain must be a data source or an entity represented in the schema.                              |
| http://www.w3.org/2000/01/rdf-schema#range  | Data/Object property | all          | Defines the data type of the data source. It can be an XSD type such as string or another entity class.                                  |