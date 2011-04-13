# Effing Package Management.

## Overview

    % gem install fpm
    % fpm -s <source type> -t <target type> [options]
    
Package source types:

  * "dir" - make a package from directories or files
  * "rpm" - make a package from an RPM
  * "gem" - make a package from a Rubygem
  
Target package typeS:

  * "rpm" - produce an RPM
  * "deb" - produce a .deb
  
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
* [[Convert pypi (python) to native|convert_python]] (not written yet)
* [[Moving from debuild/dh_make to fpm|Debuild-to-fpm]]

