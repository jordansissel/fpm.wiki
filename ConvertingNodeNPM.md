
## Use case: Deploying NPMs

Node has it's own package manager. Cool.

Puppet doesn't have support for npm, but it's easy to now convert npms to debs!

    # Produce .deb packages for jsdom and any dependencies.
    % fpm-npm -t deb -n jsdom
    npm info it worked if it ends with ok
    npm info using npm@0.2.13-3
    npm info using node@v0.3.1
    npm info fetch http://registry.npmjs.org/jsdom/-/jsdom-0.1.22.tgz

    ... blah blah blah ...

    # Now we have htmlparser and jsdom .deb packages
    % ls nodejs*.deb
    nodejs-htmlparser-1.7.3-1_all.deb  nodejs-jsdom-0.1.22-1_all.deb

    % dpkg --info nodejs-jsdom-0.1.23-1_all.deb
     ...
     Package: nodejs-jsdom
     Version: 0.1.23-1
     Architecture: all
     Maintainer: Elijah Insua <tmpvar@gmail.com>
     Depends: nodejs-htmlparser (= 1.7.3)
     ...

    % sudo dpkg -i nodejs-htmlparser-1.7.3-1_all.deb nodejs-jsdom-0.1.23-1_all.deb
    % dpkg -l | grep nodejs-     
    ii  nodejs-htmlparser                               1.7.3-1
    ii  nodejs-jsdom                                    0.1.23-1

Voila.
