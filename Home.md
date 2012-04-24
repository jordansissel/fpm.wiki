# Effing Package Management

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
  * "solaris" - produce a solaris package (for use with pkgadd). NB Solaris is not yet implemented in the new API - creation of SVR4 packages currently requires use of version 0.3.x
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
        --iteration ITERATION        (optional) Set the iteration value for this package ('release' for RPM).
        --epoch EPOCH                (optional) Set epoch value for this package.
    -d, --depends DEPENDENCY
        --category SECTION_OR_GROUP
        --provides PROVIDES
        --conflicts CONFLICTS
        --replaces REPLACES
        --config-files PATH          (optional) Treat path as a configuration file. Uses conffiles in deb or %config
                                     in rpm. (/etc/package.conf)
    -a, --architecture ARCHITECTURE
    -m, --maintainer MAINTAINER
    -C DIRECTORY                     Change directory before searching for files
    -t PACKAGE_TYPE                  the type of package you want to create
    -s SOURCE_TYPE                   what to build the package from
    -S PACKAGE_SUFFIX                which suffix to append to package and dependencies
        --prefix PREFIX              A path to prefix files with when building the target package. This may not be
                                     necessary for all source types. For example, the 'gem' type will prefix with
                                     your gem directory (gem env | grep -A1 PATHS:)
    -e, --edit                       Edit the specfile before building
    -x, --exclude PATTERN            Exclude paths matching pattern (according to tar --exclude)
        --post-install SCRIPTPATH    Add a post-install action. This script will be included in the resulting package
        --pre-install SCRIPTPATH     Add a pre-install action. This script will be included in the resulting package
        --pre-uninstall SCRIPTPATH   Add a pre-uninstall action. This script will be included in the resulting package
        --post-uninstall SCRIPTPATH  Add a post-uninstall action. This script will be included in the resulting package
        --description DESCRIPTION    Add a description for this package.
        --url URL                    Add a url for this package.
        --inputs FILEPATH            The path to a file containing a newline-separated list of files and dirs to package.
                                     Pass - as the only argument to have the list of files and dirs read from STDIN (e.g.
                                     fpm -s dir -t deb - < FILELIST)
        --gem-bin-path DIRECTORY     (gem source only) The directory to install gem executables
        --gem-package-prefix PREFIX  (gem source only) Prefix for gem packages
        --gem-gem PATH_TO_GEM        (gem source only) The path to the 'gem' tool (defaults to 'gem' and searches
                                     your $PATH)
        --python-bin PYTHON_BINARY_LOCATION
                                     (python source only) The path to the python you want to run. Default is 'python'
        --python-easyinstall EASY_INSTALL_PATH
                                     (python source only) The path to your easy_install tool. Default is 'easy_install'
        --python-pypi PYPI_SERVER    (python source only) PyPi Server uri for retrieving packages. Default
                                     is 'http://pypi.python.org/simple'
        --python-package-name-prefix PREFIX
                                     (python source only) Prefix for python packages
        --deb-ignore-iteration-in-dependencies
                                     (deb target only) For = dependencies, allow iterations on the specified
                                     version.  Default is to be specific.
        --deb-pre-depends DEPENDENCY (deb target only) Add DEPENDENCY as Pre-Depends.
        --deb-custom-control FILEPATH
                                     (deb target only) Custom version of the Debian control file.