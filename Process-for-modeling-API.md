#Process For Modeling API's
##I. Identify Participants
* distinguish between those inside your organization and outside of it
* For example: McDonalds may have several participants:
  1. cashier
  1. burger maker
  1. fries maker
  1. customer
  1. other customers

##II. What are the activities (of the participants)?
* What are the goals involved?
* Be specific about what each participant actually does, and most importantly, the **order** that things are occurring.

##III. Break the activities into steps
* Pay close attention to how these are ordered, and who is performing this

##IV. Create API  definitions
1. identify the resources
  - find the nouns
  - think about how you will model these (ie. collection, object, line items)
1. take the actions we've already specified and map these into HTTP verbs
  - for the most part, you want to stick with the basic ones: 
    * Create
    * Read
    * Update
    * Delete
    * Patch

##V. Validate your API - the most **important** step
1. Map out each flow with the actions and resources you have defined
1. Fill in any gaps, and assign them to resources as necessary
  - if you are having a hard time - this is a red flag, go back and make sure you did not miss something

