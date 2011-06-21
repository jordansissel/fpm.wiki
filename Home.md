# Effing Package Management.

## Overview

    % gem install fpm
    % fpm -s <source type> -t <target type> [options]
    
Package source types:

  * "dir" - make a package from directories or files
  * "rpm" - make a package from an RPM
  * "gem" - make a package from a Rubygem
  * "python" - make a package from a python module (via easy_install or local setup.py)
  
Target package types:

  * "rpm" - produce an RPM
  * "deb" - produce a .deb
  * "solaris" - produce a solaris package (for use with pkgadd)
  * "puppet" - produce a puppet module
  
Examples:

This will produce an rpm package named 'slashbin' containing all files in /bin
and /sbin 

    % fpm -s dir -t rpm -n "slashbin" -v 1.0 /bin /sbin
    ...
    Created /home/jls/slashbin-1.0.x86_64.rpm
    
    % rpm -qp slashbin-1.0.x86_64.rpm -l |head -3
    /bin
    /bin/bash
    /bin/bunzip2
    
Above, 'x86_64' was automatically chosen as the architecture. If you want to
package something as 'noarch' (or 'all' in debian), you use the '-a' flag:

    % fpm -s dir -t deb -a all -n cron-init-script -v 1.0 /etc/init.d/cron
    ...
    Created /home/jls/cron-init-script_1.0_all.deb


## Use Cases

* [[Package things that use 'make install'|PackageMakeInstall]]
* [[Package files|PackageSimpleFiles]] (example: packaging hudson)
* [[Convert npm (nodejs) to native packages|ConvertingNodeNPM]]
* [[Convert gem to native|ConvertingGems]]
* [[Convert python/pypi to native|ConvertingPython]]
* [[Moving from debuild/dh_make to fpm|Debuild-to-fpm]]

# Usage


    Usage: fpm [options]
        -p, --package PACKAGEFILE        The package file to manage
        -n, --name PACKAGENAME           What name to give to the package
        -v, --version VERSION            version to give the package
            --epoch EPOCH                (optional) Set epoch value for this package.
        -d, --depends DEPENDENCY
            --provides PROVIDES
        -a, --architecture ARCHITECTURE
        -m, --maintainer MAINTAINER
        -C DIRECTORY                     Change directory before searching for files
        -t PACKAGE_TYPE                  the type of package you want to create
        -s SOURCE_TYPE                   what to build the package from
        -S PACKAGE_SUFFIX                which suffix to append to package and dependencies
            --prefix PREFIX              A path to prefix files with when building the target package. This may not be necessary for all source types. For example, the 'gem' type will prefix with your gem directory (gem env | grep -A1 PATHS:)
        -e, --edit                       Edit the specfile before building
        -x, --exclude PATTERN            Exclude paths matching pattern (according to tar --exclude)
            --post-install SCRIPTPATH    Add a post-install action. This script will be included in the resulting package
            --pre-install SCRIPTPATH     Add a pre-install action. This script will be included in the resulting package
            --pre-uninstall SCRIPTPATH   Add a pre-uninstall action. This script will be included in the resulting package
            --post-uninstall SCRIPTPATH  Add a post-uninstall action. This script will be included in the resulting package
            --description DESCRIPTION    Add a description for this package.
            --url URL                    Add a url for this package.
            --gem-bin-path DIRECTORY     (gem source only) The directory to install gem executables

