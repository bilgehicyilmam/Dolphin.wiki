# W3C Web Annotation Data Model

The Web Annotation Data Model is a model that facilitates the sharing and reuse of annotations across various hardware and software platforms. Annotating is building connections between various pieces of data. Annotations are usually used to communicate information about a resource or associations between resources. For example, a comment on a web page, photo, video, or blog post can be considered as an annotation. This system enables users to add, change, or remove information from a resource.

Web annotation is a way to express opinions freely on the web. Users can rate web content for its usefulness or suitability. They can build communities of common interests by sharing annotations. Publishers can add value to their content. Web Annotation is a standard way of creating similar annotations for digital content that is standardized by the W3C Web Annotation Working Group. The standardization include [Web Annotation Data Model](https://www.w3.org/TR/annotation-model/), [Web Annotation Vocabulary](https://www.w3.org/TR/annotation-vocab/), [Web Annotation Protocol](https://www.w3.org/TR/annotation-protocol/), [Embedding Web Annotations in HTML](https://www.w3.org/TR/annotation-html/), and [Selectors and States](https://www.w3.org/TR/selectors-states/). They all define a serialization of the Web annotation-specific profile of JSON-LD.

### Web Annotation Principles

Annotations are a set of connected resources that can be either a Body or a Target. The body is related to the target, and the nature of the relationship depends on the intention of the annotation. Annotations can contain text, image, video, etc. The image below displays the relationship between annotation, the body of information, and the target.

![image](https://user-images.githubusercontent.com/61224886/98114997-27c4f600-1eb7-11eb-95c1-cdff2a08008e.png)

 - Annotation is a graph with a root that depicts a relationship with different resources.
 - Bodies and Targets are the two main resources that participate in this relationship.
 - Annotations can have zero or more Bodies and one or more Targets.
 - The content of the Body describes Target.
 - Annotations, bodies, and targets all have their own properties embracing creation and descriptive info.
 - Motivation resource represents the intention behind the creation of an Annotation or inclusion of Target and Body.

### Some Examples of Web Annotation Framework
#### EXAMPLE 1: Basic Annotation Model
**Example Use Case:** Alice posts a comment on a web page. In this example post is the body resource, the web page is the target resource.

```
{
  "@context": "http://www.w3.org/ns/anno.jsonld",
  "id": "http://example.org/anno1",
  "type": "Annotation",
  "body": "http://example.org/post1",
  "target": "http://example.com/page1"
}
```

#### EXAMPLE 2: External Web Resources
**Example Use Case:** Emily publishes an mp3 file on the web site that is about an analysis of a patent. Then, she posts a PDF file about it. In this example PDF file is the body, mp3 file is the target.

```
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

#### EXAMPLE 3: Annotations without a Body
**Example Use Case:** Alex highlights a particular region of his book with a yellow pen, and doesn't give any comment. In this example, the body is omitted.

```
{
  "@context": "http://www.w3.org/ns/anno.jsonld",
  "id": "http://example.org/anno27",
  "type": "Annotation",
  "target": "http://example.org/ebook1"
}
```


### References:
* https://www.w3.org/TR/annotation-model/
* https://www.youtube.com/watch?v=m2cJNDs7y2Y