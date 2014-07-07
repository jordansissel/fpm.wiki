Feature Requests
================

  1. **Create a package from Git source**
   * Example:

````
fpm -s git -t deb -v branch path/to/git/repo
````

  2. **Create a package from rmp spec file**
    * Example:

````
frpm -s spec -t rpm mypackage.spec mypackage.rpm
````