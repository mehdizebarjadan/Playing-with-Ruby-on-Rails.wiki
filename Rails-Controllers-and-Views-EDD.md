###  [Home](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki)   > [Rails](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Rails-framework) > [Controllers and Views](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Rails-Controllers-and-Views) > Error Driven Development

## Error Driven Development

There are different ways you can build features. One way is to try building multiple features at a time and then test to see whether those features are working. This approach where the developer tries to build too many features at once, without testing whether each feature is working, can be frustrating as it often takes much longer.

This new approach we're going to show you is called error driven development.  It's not quite like TDD (Test Driven Development), which you will learn more in the next chapter, but the basic philosophy of this approach is as follows:

1. Before building the feature, test it - this may be a little absurd as you haven't built the feature yet, but because you haven't built it yet, rails should give you an error right?
1. Read the error Rails provides
1. From the error message, implement one task at a time   

Please watch the videos below as it gives you a good example of how you may use error driven development to build features, one at a time. To help you understand how EDD works, we kind of went pretty heavy on EDD (generating an error for every single task). For normal projects, you don't have to go as far as we did in generating an error for every single task, but kind of seeing how we did it on the extreme end will help you get a better idea what this is and how it may help your workflow.