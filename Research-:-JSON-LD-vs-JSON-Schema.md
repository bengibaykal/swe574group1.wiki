# Difference Between JSON Schema & JSON-LD

## JSON Schema 

JSON Schema is a specification for JSON based format for defining the structure of JSON data. In other words, JSON Schema is a definition for what a JSON file should contain.

Benefits of JSON Schema 
* Describes your existing data format.
* Clear, human- and machine-readable documentation.
* Complete structural validation, useful for automated testing.
* Complete structural validation, validating client-submitted data.

**Example JSON Schema**
```
{
  "$id": "https://example.com/geographical-location.schema.json",
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "Longitude and Latitude Values",
  "description": "A geographical coordinate.",
  "required": [ "latitude", "longitude" ],
  "type": "object",
  "properties": {
    "latitude": {
      "type": "number",
      "minimum": -90,
      "maximum": 90
    },
    "longitude": {
      "type": "number",
      "minimum": -180,
      "maximum": 180
    }
  }
}
```
**Data**
```
{
  "latitude": 48.858093,
  "longitude": 2.294694
}
```

We can use [JSON Schema - Object Validator](https://jsonschemalint.com/#!/version/draft-07/markup/json) while creating JSON objects based on a specified JSON Schema, see below example; 

![](https://github.com/bengibaykal/swe574group1/blob/master/Research_Files/JSONSchema.JPG)

## JSON-LD