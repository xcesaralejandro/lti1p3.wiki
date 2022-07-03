Before starting with the functions that the package provides, it is necessary to understand the roles that exist in the vocabulary defined in the LTI 1.3 standard. 

[>>> See role vocabularies HERE <<<](http://www.imsglobal.org/spec/lti/v1p3/#role-vocabularies)


If we look at the role tables, these are made up of four scopes: system, institution, membership and person (Although the latter are deprecated, they can still exist). Below, in the point "A.2.3.1 Context sub-roles" a grouping of roles is shown without deepening the scope, with a logic of main role and sub-roles, from there the package is based to make some functions available that will allow you to check the role of a user.

Eventually the roles of a user can vary depending on the context, while others are general. The package is transparent and on each launch it will store all the roles passed by the LMS and associate them to the context where the LTI is being launched, even if it is a higher context role.

Note that there may be a mismatch between the current roles in the LMS and those stored in the LTI. If a user does not launch the LTI, it has no way of knowing the user's current roles. Therefore, if a user does not re-enter the LTI anymore and their roles change, there will be a lag for the roles that are stored.

Roles will always be updated for the user in the LTI when it is launched and you can use LTI Advantage Names and Roles Service (NRPS) for update the roles without depend of user access.

Behind the scenes, user roles are managed by a different model than user, eventually you will be able to bring in all the roles of a user or work with eloquent as usual.
If you are working in a particular context, you will need the roles of that context, so these thoughtful methods for managing LTI roles will help make your life easier.

Once you query the roles of a context, the model will keep them inside an array in the respective class instance to avoid multiple queries, since the roles should change (update) only on LTI launch.

With this in mind, we describe methods that will help you manipulate roles.

The ````$user```` variable is an instance of the ````User```` model. The ````$context```` variable is a reference to the ````Context```` model.




`$user->isAdmin($context)`

`$user->isContentDeveloper($context)`

`$user->isInstructor($context)`

`$user->isLearner($context)`

`$user->isManager($context)`

`$user->isMentor($context)`

`$user->isOfficer($context)`

`$user->isMember($context)`

`$user->isTestUser($context)`


By default, the above functions will search for sub-roles in all scopes (system, institution, membership and person), the sub-roles for each "Main Role" are defined as an array within the package configuration file, for which, you can modify them from there in case you need it.
The user class has a trait that takes care of the roles and has some static properties that will serve to pass as a scope filter to the previous functions.

`public static $SYSTEM_ROLES = 'http://purl.imsglobal.org/vocab/lis/v2/system/person#';`

`public static $INSTITUTIONAL_ROLES = 'http://purl.imsglobal.org/vocab/lis/v2/institution/person#';`

`public static $CONTEX_ROLES = 'http://purl.imsglobal.org/vocab/lis/v2/membership#';`

`public static $PERSON_ROLES = 'http://purl.imsglobal.org/vocab/lti/system/person#';`


Then, you can query for a main role in a particular scope as follows:

`use App\Models\User;`

`$user->isAdmin($context, User::$CONTEX_ROLES)`

`$user->isContentDeveloper($context, User::$CONTEX_ROLES)`

`$user->isInstructor($context, User::$CONTEX_ROLES)`

`$user->isLearner($context, User::$CONTEX_ROLES)`

`$user->isManager($context, User::$CONTEX_ROLES)`

`$user->isMentor($context, User::$CONTEX_ROLES)`

`$user->isOfficer($context, User::$CONTEX_ROLES)`

`$user->isMember($context, User::$CONTEX_ROLES)`

`$user->isTestUser($context, User::$CONTEX_ROLES)`


Now we will list some functions that may be useful to you.

**"Friendly role": It is the role without the specification prefix**


Returns the roles in a friendly and unique way, this means that if the role is repeated in different scopes, it will only be shown once.

`$user->getAllRoles($context) `


Returns the system roles in a friendly way

`$user->getSystemRoles($context)`


Returns institutional roles in a friendly way

`$user->getInstitutionRoles($context)`


Returns context roles in a friendly way

`$user->getContextRoles($context)`


Return person roles in a friendly way

`$user->getPersonRoles($context)`


It receives an array of roles and a context (understand context as the static variables that contain the scope).
Returns a boolean in case of having any of the roles, if a context is not passed it will be searched in all contexts.

`$user->hasSomeRolesOf(Context $context, array $role_list, ?string $role_context=null)`


**Example**

It will look for the roles in all scopes and returns true if it finds any

`$user->hasSomeRolesOf($context, ['Administrator', 'Instructor'])`


It will look for the roles in the context scope and return true if it finds any

`$user->hasSomeRolesOf($context, ['Administrator', 'Instructor'], User::$CONTEX_ROLES)`


It receives a role name and a context (understand context as the static variables that contain the scope).
Returns a bolean in case of having the role, if a context is not passed it will be searched in all contexts.

`$user->hasRole(Context $context, string $role_name , ?string $role_context = null)`


**Example**

Will look for the role in all scopes

`$user->hasRole($context, 'Administrator')`


Will look for the role in the person scope

`$user->hasRole($context, 'Administrator', User::$CONTEX_ROLES)`
