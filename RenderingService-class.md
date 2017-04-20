# [RenderingService](https://github.com/IntegrOwlDiff/owl-diff-engine/blob/master/src/main/java/org/protege/owl/diff/service/RenderingService.java)

This class can create the string representation of 

* OWL entities
* Differences between entities

And it can create OWL entities from rendering strings.

#### The fields of the class:
* OWLDataFactory - to create OWL object
* Engine - this calculates the differences between OWL objects, using the most appropriate algorythm.
* sourceRenderer and targetRenderer - this two ar object of a deprecated class which can do the renderings
* surceWriter and targetWriter - this two are object of an inner class
* targetNameToEntityMap - this Map contains String - OWLEntity pairs

#### The most important methods of the branch:
* static RenderingService get (Engine) - it returns a new RenderingService with the given engine. It's not a constructor.
* static List<String> getDefaultLanguages - it returns a list thatcontains the default language of the locale of the running JVM instance and english.
* methods, which give a short form to the given ontology
* setters to the renderer objects
* renderer methods, which render OWLObjects, and EntityBasedDiffs (it contains the difference between entities)
* getRenderer, which returns a renderer object

