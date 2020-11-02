# W3C Web Annotation Data Model

The Web Annotation Data Model is a model that facilitates the sharing and reuse of annotations across various hardware and software platforms. Annotations are usually used to communicate information about a resource or associations between resources. For example, a comment on a web page, photo, video, or blog post can be considered as an annotation. This system enables users to add, change, or remove information from a resource.

Web annotation is a way to express opinions freely on the web. Users can rate web content for its usefulness or suitability. They can build communities of common interests by sharing annotations. Publishers can add value to their content. Web Annotation is a standard for creating similar annotations on the web for digital content. It's standardized by the W3C Web Annotation Working Group.

Annotations are a set of connected resources that can be either a Body or a Target. Annotations can have zero or more bodies and one or more targets. The content of the body describes the target.

#### EXAMPLE 1: Basic Annotation Model
{
  "@context": "http://www.w3.org/ns/anno.jsonld",

  "id": "http://example.org/anno1",

  "type": "Annotation",

  "body": "http://example.org/post1",

  "target": "http://example.com/page1"
}

#### EXAMPLE 2: External Web Resources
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
### References:
(https://www.w3.org/TR/annotation-model/)