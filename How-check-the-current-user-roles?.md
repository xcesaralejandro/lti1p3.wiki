Before starting with the functions that the package provides, it is necessary to understand the roles that exist in the vocabulary defined in the LTI 1.3 standard. 

[>>> See role vocabularies HERE <<<](http://www.imsglobal.org/spec/lti/v1p3/#role-vocabularies)

If we look at the role tables, these are made up of four scopes: system, institution, membership and person (Although the latter are deprecated, they can still exist). Below, in the point "A.2.3.1 Context sub-roles" a grouping of roles is shown without deepening the scope, with a logic of main role and sub-roles, from there the package is based to make some functions available that will allow you to check the role of a user.
use Illuminate\Support\Facades\Auth;

`Auth::user()->isAdmin()`

`Auth::user()->isContentDeveloper()`

`Auth::user()->isInstructor()`

`Auth::user()->isLearner()`

`Auth::user()->isManager()`

`Auth::user()->isMentor()`

`Auth::user()->isOfficer()`

`Auth::user()->isMember()`

`Auth::user()->isTestUser()`


By default, the above functions will search for sub-roles in all scopes (system, institution, membership and person), the sub-roles for each "Main Role" are defined as an array within the package configuration file, for which, you can modify them from there in case you need it.
La clase usuario cuenta con un trait que se encarga de los roles y cuenta con algunas propiedades estaticas que servirán para pasar como filtro de scope a las funciones anteriores.

`public static $SYSTEM_ROLES = 'http://purl.imsglobal.org/vocab/lis/v2/system/person#';`

`public static $INSTITUTIONAL_ROLES = 'http://purl.imsglobal.org/vocab/lis/v2/institution/person#';`

`public static $CONTEX_ROLES = 'http://purl.imsglobal.org/vocab/lis/v2/membership#';`

`public static $PERSON_ROLES = 'http://purl.imsglobal.org/vocab/lti/system/person#';`

Then, you can query for a main role in a particular scope as follows:

`use Illuminate\Support\Facades\Auth;`

`use App\Models\User;`

`Auth::user()->isAdmin(User::$CONTEX_ROLES)`

`Auth::user()->isContentDeveloper(User::$CONTEX_ROLES)`

`Auth::user()->isInstructor(User::$CONTEX_ROLES)`

`Auth::user()->isLearner(User::$CONTEX_ROLES)`

`Auth::user()->isManager(User::$CONTEX_ROLES)`

`Auth::user()->isMentor(User::$CONTEX_ROLES)`

`Auth::user()->isOfficer(User::$CONTEX_ROLES)`

`Auth::user()->isMember(User::$CONTEX_ROLES)`

`Auth::user()->isTestUser(User::$CONTEX_ROLES)`

Now we will list some functions that may be useful to you.
**"Friendly role": It is the role without the specification prefix**

Returns the roles in a friendly and unique way, this means that if the role is repeated in different scopes, it will only be shown once.

`Auth::user()->getAllRoles() `

Returns the system roles in a friendly way

`Auth::user()->getSystemRoles()`

Returns institutional roles in a friendly way

`Auth::user()->getInstitutionRoles()`

Returns context roles in a friendly way

`Auth::user()->getContextRoles()`

Return person roles in a friendly way

`Auth::user()->getPersonRoles()`

It receives an array of roles and a context (understand context as the static variables that contain the scope).
Returns a boolean in case of having any of the roles, if a context is not passed it will be searched in all contexts.

`Auth::user()->hasSomeRolesOf(array $role_list, ?string $role_context=null)`

**Example**
It will look for the roles in all scopes and returns true if it finds any

`Auth::user()->hasSomeRolesOf(['Administrator', 'Instructor'])`

It will look for the roles in the context scope and return true if it finds any

`Auth::user()->hasSomeRolesOf(['Administrator', 'Instructor'], User::$CONTEX_ROLES)`

It receives a role name and a context (understand context as the static variables that contain the scope).
Returns a bolean in case of having the role, if a context is not passed it will be searched in all contexts.

`Auth::user()->hasRole(string $role_name , ?string $role_context = null)`

**Example**
Will look for the role in all scopes

`Auth::user()->hasRole('Administrator')`

Will look for the role in the person scope

`Auth::user()->hasRole('Administrator', User::$CONTEX_ROLES)`
