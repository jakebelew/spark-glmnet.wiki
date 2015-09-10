Complete the faster version of CD

Clean up code (review, improve naming, remove non-submit utils)

Finalize LR and CD parameters

Complete LR unit test and create CD unit test

Complete project documentation, code comments and attribution

Put in static, named timer from existing utils - keep both version of CD avail for side-by-side speed comparison

### Technical Issues:
* lambdas different in each fold - how to correlate them in paramMap averaging and in final best lambda value? Answer: Use lamba indices, not values.
* do regParam (lambda) and elasticNetParam (alpha) correspond one-to-one between CD and OWLQN? Answer: Yes 
* would OWLQN MM use a sequence of lambdas calculated in the same way as CD or another way? Yes
* would OWLQN MM benefit from warm-start lambdas? Answer: Yes