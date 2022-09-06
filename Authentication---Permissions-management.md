One of the benefits of LightRest is the annotation-driven authentication and permissions system. 
The ``@Authenticated`` annotation on a method tells LightRest to only accept requests from authenticated users. Authentication is done by the Authentication manager you have written to adapt to your system. 

The ``@Relationship`` annotation tells LightRest to only accept requests when the ID of the user making the request is the subject of the Zanzibar relation specified in the annotation. **Using this annotation on a method requires you to also write the ``@Authenticated`` annotation**

Let's see an example

**TO-DO**