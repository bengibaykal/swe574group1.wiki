
## 1. Concept

## Annotation
Annotations are used to transmit information about a resource or associations between resources. Simple examples include a comment or tag on a single web page or image, a blog post about a news article.

An annotation is considered to be a set of connected resources, typically including a **_body_** and **_target_**, and conveys that the body is related to the target.

![image](https://user-images.githubusercontent.com/55947787/74608884-e8226800-50f5-11ea-9f76-86eb54466950.png)

## Web Annotation Data Model
The Web Annotation Data Model specification describes a structured _model_ and _format_ to enable annotations to be shared and reused across different hardware and software platforms. It provides sufficient richness of expression to satisfy complex requirements while remaining simple enough to also allow for the most common use cases, such as attaching a piece of text to a single web resource.


The specification provides a specific JSON format for ease of creation and consumption of annotations. 


EXAMPLE 1: Basic Annotation Model
```json
{
   "@context": "http://www.w3.org/ns/anno.jsonld",
   "id": "http://example.org/anno1",
   "type": "Annotation",
   "body": "http://example.org/post1",
   "target": "http://example.com/page1"
 }
```
EXAMPLE 2: External Web Resources
```json
{
  "@context": "http://www.w3.org/ns/anno.jsonld",
  "id": "http://example.org/anno2",
  "type": "Annotation",
  "body": {
    "id": "http://example.org/analysis1.mp3",
    "format": "audio/mpeg",
    "language": "fr"
  },
  "target": {
    "id": "http://example.gov/patent1.pdf",
    "format": "application/pdf",
    "language": ["en", "ar"],
    "textDirection": "ltr",
    "processingLanguage": "en"
  }
}
```

## 2. Implementation with Django Rest Framework

* Annotations Tutorial  [Per-paragraph commenting app](https://piratelearner.com/en/C/course/computer-science/django/annotations-tutorial-doing-it-with-django-rest-framework/22/)


## 3. Current State of Applications of Web Annotations
* What annotation tools or services are currently available?
Among the more widely used services are Diigo, Mendeley, DocumentCloud, RapGenius, Good Reader and Notable PDF. A curated list of ten annotation tools from April 2017 includes zipBoard, UserSnap, PageProofer, JIRA Capture, BugHerd, Scrible, Hypothesis, Diigo, TrackDuck and Twiddla.    
The list of efforts of [Hypothesis](https://docs.google.com/spreadsheets/d/1f86L7vgHUW9wSLNNSunhjmtxtg6KlCOVpHGKbqUzW-Y/edit#gid=0)    
Mosaic browser that was released in 1993 had support for annotations. Third Voice was an annotation service during 1999-2001. Predating this, there have been other open-source annotation apps: CritSuite, JotBot, ComMentor and Xanadu. Angel-funded Fleck existed during 2006-2008. At the 2013 I Annotate Conference, many new services were presented: Domeo, Maphub, Pelagios, Authorea, dotdotdot, Hypothes.is.    






