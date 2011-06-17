Hackfest? WAT U SAY?
=====================
So yeah. Jordan had this awesome idea to do a hackfest at DevOps Days Mt. View in June to get fpm totally cloud ready, elastically scalable, and highly available, it is going to revolutionize package management with greater efficiencies by focusing on core competencies to achieve maximum synergy.
Awesome idea so let's use this page as a place to jot ideas down before then.

# beer
Screw the pretentious "homebrew" label. We like BEER. And the only appropriate repository for an "effing package manager" is beer.

Main goal is that it works as smoothly as homebrew does. Possible ideas are JSON descriptors for specific platforms i.e:

```json
{"name":b.ns.zerigo.net."curl",
  "version":"7.2",
  "deps":{
  	"deb":["somepackage-dev","someotherpackage-dev"],
  	"rpm":["somepackage-devel","someotherpackage-devel"]
  	},
  "other_shit":"here"
}
```

# Review existing package builder tools

* homebrew
* archlinux pacman ([example](http://projects.archlinux.org/svntogit/packages.git/tree/curl/repos/extra-x86_64/PKGBUILD))
* gentoo ebuild
* freebsd ports
* debian's build system (is there one? yes, there is, and it makes you want to die.)
* pkgsrc

I'd also want to quickly package an application from its definition

* convert rpmspec, source rpm, source deb, etc to fpm's "package definition" format (whatever that ends up being)
* read bundler (gemspec files)
* npm package.json
* maven files
* jarfiles
* also maybe create a maven plugin to target fpm to build packages of different types (using jruby/fpm?)

Figure out what we like, what sucks, what is missing. 

# Write or find a good repo manager

* apt/deb. reprepro is shitty. apt-ftparchive is OK, but you still need to figure out all the gpg signing crap yourself. Also you have to hand-maintain the Release files, etc. Sucky
* yum/rpm. mrepo is ok, but still isn't awesome for certain circumstances. It also appears to be abandonware. "createrepo" makes yum-compatible repos trivial to create and maintain, so that might be worth looking at.

Even if we don't make a rounder wheel for this, it'd be good to have repo documentation here on the FPM wiki. This 'repo documnetation' must not include any backwards, sideways, or otherwise bullshit to maintain a repo. It needs to be simple "publish this package to this repo"

# FPM improvements

* Support targets of chef and puppet.
* document how to write a custom target
* document how to write a custom source