***
### Version 3.0.0

**1.- Deep linking support.** 

Support for deep link launches is added. This generates changes in the LTI launch methods (See point 2). A new class is implemented to generate responses of type _Deep Linking_ and can be found at: ````xcesaralejandro\lti1p3\Classes\DeepLinkingResponse````.

**2.- Goodbye to the launch method onLaunch()** 

Previously you only had to worry about starting your application in the ````onLaunch()```` method, there the initial message was already signed and the message type was ignored and treated as a resource hook due to lack of support. for _Deep Linking_. The method is now renamed based on the initial message type based on the standard. ````onLaunch()```` is now called ````onResourceLinkRequest()```` and ````onDeepLinkingRequest()```` is added. If your application doesn't use _Deep Linking_, handling the launch in ````onResourceLinkRequest()```` should suffice. 

**3.- Hello launch ids** 

Since sessions were easily lost or overwritten when launching the same LTI in multiple browser tabs, maintaining LTI launch data was a problem. Now items related to the LTI release are stored in the database under an identifier that will allow the information to be retrieved later, the identifier must be passed constantly between URL changes.

**4.- Aids for handling identifiers**

Constantly passing the identifier between URLs and then retrieving the data is somewhat tedious, so a middleware called ````lti_instance_recovery```` appears that will verify the existence of a parameter called ````lti1p3_instance_id```` inside the ````Request````, if it exists, will retrieve the instance and include it within the same ````Request````. You can also use ````Instance::RecoveryFromId($ID)```` to retrieve data from an instance manually.

Passing the instance identifier to the view shouldn't be a problem, but if we have a lot of forms creating _inputs hidden_ can be inelegant. Failing that, use the ````@addinstance($instance_id)```` directive which will add an _input hidden_ for you.