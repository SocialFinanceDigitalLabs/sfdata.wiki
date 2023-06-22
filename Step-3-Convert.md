# Pipeline Step 3 - Data Type Conversion

We now have a stream of 'data cells' with a reference to the specification for that cell. This is in most circumstances not the most optimal place to do this, but one good reason for converting data types here is that we still have an exact reference to where the data came from. This is very useful for error reporting where we can give accurate row and column locators for the error.

Other reasons for doing it here is that in case of duplicate records appearing in the file, we may reduce the number of collisions (different value for the same key) by converting the data to a more canonical form.

Typical converters here are converting strings to numbers, dates, booleans, etc. as well as matching of strings to a controlled vocabulary (categorical). We may also want to do some data cleaning here, such as removing leading and trailing whitespace, or removing characters that are not allowed in the data.

This step is probably one of the most configurable in that depending on the end result we may treat the same data in very different ways. An obvious example is between lenient and strict processing. For some uses, we can only accept exact values, i.e. we throw away anything that doesn't match the specification. However, for other cases this may not matter at all, and in fact we need to see all the records no matter what their content is.

There may also be cases where we are happy to pass on Python objects, such as datetime objects, or in other cases where we want to serialise these to strings in a well-known format. 

The resulting output of this step is a stream of data cells with the data converted to the desired type as well as optional reports of errors.

We have in the past used a few different ways of achieving this - in some we attach errors to the stream and collect them at the end, in others we have a separate stream/log of errors. We probably need to look at the different required outputs and decide on the best way to support these. 



