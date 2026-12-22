# IDOR - Insecure Direct Object Reference (Authorization Bypass)

* A type of access control vulnerability, when an application uses user-applied input to access objects directly, like *manipulating the URL*.
* Made it to Top Ten in OWASP 2007.
* Web applications use references to determine what data to return when we make a request.
* This vulnerability happens when the web server does not check whether the authorized person itself is making the request.

* **Authentication**: Verification of one's identity (Username and password).
* **Authorization**: Defines the access permissions a person has (Whether a person is allowed to view admin page).

* **Enumeration**: Trying every number in turn starting from 1.

## Privilege Escalation Types

* **Vertical privilege escalation**: Gaining access to more features (Normal user **gaining access to admin privileges**).
* **Horizontal privilege escalation**: Using an authorized feature but **gaining access to unauthorized accounts** (Being able to gain access to someone else's account having same privileges as you).

* IDOR - Horizontal privilege escalation
