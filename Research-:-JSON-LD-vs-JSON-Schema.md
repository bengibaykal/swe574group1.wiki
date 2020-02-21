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

JSON-LD stands for JavaScript Object Notation for Linked Data, which consists of multi-dimensional arrays

It is an implementation forma[Schema.org](https://schema.org/docs/schemas.html)t for structuring data similar to Microdata and RDFa. Typically, in terms of SEO, JSON-LD is implemented leveraging the Schema.org vocabulary, a joint effort by Google, Bing, Yahoo!, and Yandex in 2011 to create a unified structured data vocabulary for the web. 

### What does JSON-LD do?

JSON-LD annotates elements on a page, structuring the data, which can then be used by search engines to disambiguate elements and establish facts surrounding entities, which is then associated with creating a more organized, better web overall.

As it is supported by World Wide Web Consortium and officially used by Google for search engine, the importance of JSON-LD is increasing day by day.

![](https://github.com/bengibaykal/swe574group1/blob/master/Research_Files/JSONLD.png)

We can use [Schema.org](https://schema.org/docs/schemas.html) to structure the JSON-LD and then we can embed in our HTML as below; 

```
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "CreativeWork",
  "name": "Branding for Dino ’R’ Us",
  "author": {
    "@type": "Person",
    "name": "Thomas J Bradley"
  },
  "image": "https://thomasjbradley.ca/images/dinos-r-us-logo.jpg",
  "url": "https://thomasjbradley.ca/dino-r-us/",
  "dateCreated": "2017-11-23",
  "description": "A massive rebrand for the Dinos ’R’ Us company.",
  "keywords": "dinosaurs, graphic, design, brand, logo"
}
<script>
```
[Here is a good example for JSON-LD implementation and how tagging works](https://www.youtube.com/watch?v=s81d0PxMjlc) You should definitely watch the video !

Additionally, Google has launched a [Structured Data Test Tool](https://search.google.com/structured-data/testing-tool?hl=tr) for testing either an URL or code snipped structure to check whether it is correctly or not. See below for test result of above example. 

![](https://github.com/bengibaykal/swe574group1/blob/master/Research_Files/GoogleTestResult.png)

Further Readings: 

https://developers.google.com/search/docs/guides/intro-structured-data

