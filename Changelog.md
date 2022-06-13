
***
### Version 2.0.0

**1.- Corrects the implementation of "deployments".** 

Previously, the deployment was linked to the platform registry, this limited the lti to be installed only once within the LMS (what a mistake...).
Now the deployment record was separated into its own table -as specified by the standard- and with this it is possible to install the LTI globally, in specific courses or as you wish.
The admin panel has been updated to support this change.

**2.- User roles are now stored locally**

Role validations are still performed at runtime, but now the roles are being stored in a table for record keeping (These can become out of date if a role is updated in the LMS and the user does not log back into the LTI) . It is possible that roles from higher contexts are repeated, since they transcend to a lower level context and currently all the roles passed by the LMS are saved, associating them with their launch context.

Roles were split into a new table and removed as a column from users.

**3.- Goodbye deleted records**

Soft deletes have been implemented for all models.

**4.- Nod to LTI Advantage**

Added a new field for platform registration: ````lti_advantage_token_url```` this allows defining an endpoint to obtain lti advantage tokens. Even though it's not implemented yet, it puts pressure on me and reminds me to keep developing. 