# Developer 1

UI:
 - Looks great
 - highly custumizable
 - navigation works well
 
 Indivdual resources:
  - Most important items shown first
  - Exellent navigation between the different examples
  - Samples themselves are clean and concise with excellent formatting
  - Good customization on the overview of each resource

Data import:
 - Found it easy to build up examples and automate using rspec and proxing to the spyrest server
 

Overall:

- Found it to be a valuable tool in documenting our extensive APIs
- Easy to setup and get running locally
- Excellent authorization controls 
- Not on the cloud which for private APIs is essential


Potential Improvements:

- Would be nice to have a docker installation with everything configured
- Might be useful to make it configurable on how many list items are captured when displaying the samples 
- Remember the description of fields even when refreshing the example data

# Developer 2

What works well
- API docs with example are generated pretty well for public API calls.

What didn’t work well
- Overview section on the home page of API doc is not auto-generated. We need to copy-paste the old content after every deployment. Same goes with the ‘Description’ section for each API call.
- There is no option to delete the whole database

Improvement Suggestion
- It’s helpful for deployment if the content in the ‘overview’ section on the home page can be auto-generated through SpyREST code.
- Is it possible to manually order the resources on the API doc site? Right now, the ordering is ensured in the SpyREST code.
- Just like ‘Delete this Example’, if we have an option to delete all the examples using a single button click, then it would be easier for development.

# Developer 3

What worked well:
Using a set of functional tests to both ensure correctness of the API, as well as a source of documentation is an excellent strategy.  (I originally said "TOTALLY RULED", but figured you wanted something that sounded more professional.)
Being able to edit the documentation in place, similar to a wiki works really well, effectively allowing an organization to crowd-source the job.
Being able to spy-rest any API, even a different endpoint is quite powerful.  I think we should consider using this to document some of the external API's we consume, and maybe document our internal private APIs


What Didn't work well:
I find the number of interlocking pieces to be a bit of a challenge sometimes.  It can be a little difficult sometimes to keep in mind which piece does what and how.  I think perhaps more visual names of the individual pieces might help?
While being able to edit the documentation right on the SpyREST web app was convenient, it did present some challenges when upgrading an API, I seem to recall needing to copy and paste from different web forms.  having the ability to somehow include canonical documentation from a source (text file? something else) would make a great feature.


# Developer 3

From a dev point of view, it would be nice if a single project included both the specs and the templates for explanations we want to include around those specs

Specs are great for examples and showing lists of available endpoints and parameters, but there also needs to be some explanation of how to use the API in general

Overall I think this is the key:

If we make it easy to create good docs, you will end up with good docs

If it's a hassle, it will not get done, as it will never be a priority over other work

I can mention specific things I'd improve about the UI of it

For example we should show the current version by default and have a dropdown for switching instead of having it as part of the "path" of getting to the docs you want

As far as the nuts and bolts of how it works, I think it's really good

# Developer 5

I didn't really use the whole thing, I just stole an existing database and ran it through sed to change the hostnames.

What worked well:
  * Rails app deployment was easy
  * the proxy seemed to work and pick out the requests and detect types/fields correctly


What didn't work well:
  * The tests are somewhat fragile and didn't entirely work for me and eventually I just ended up using a pre-existing database.  Perhaps if they were included alongside the code-base so one knows they match the API server being generated, it could ease some pain.
  
  * Storing the tables as markdown in the database as a markdown format complicated adding print view
    * Had to resort to this hack: https://code.engine.sourcefire.com/stell/api_through_ui/blob/7cb3272c4c106c59da8520674aa4662303191c3...


What needs to improve:
  * Storing the tabular data in a normalised format in the database and moving the display logic into the rails app
  * It would be cool if you could dynamically re-write the hostname within the rails app, so you could hit an internal server but show docs for a public one.
  
  Nothing else besides the operational point above (including the test with the software being documented so you know they match).

# PM 1

SpyREST allows us to provide the best possible documentation experience for our users. One of the great values of a self-documented API is that it’s always current and up to date. This simple, but valuable fact is not lost on our customers who feel like companies often forsake documentation and leave it as an afterthought. The embedded examples are great for allowing users to try API calls quickly and easily to get a feel for how the API works. From my experience, the documentation using SpyREST has been sufficient to help advanced users to use the feature.

# SE 1

"The API documentation provided for the Cisco AMP API is easy to follow and gives me the essentials of what I need to write code to get to the backend of the of AMP.  I especially like the examples that show me what I can search for and the details of the Response Fields to let me know what to expect in return.  The only criticism I have is making sure that all of the returnable data that is available in the Response Fields, because I have found some instances where this data was missing, but this quickly fixed by the developers."

# QA 2
Spy rest was a useful tool for us, for the following reasons:
as  the end points were documented using unit tests
 developers would write the documentation for a simiar audience
Documentation is less likely to get out of date
For the styling of the output, it was reasonably easy to style to match existing site

