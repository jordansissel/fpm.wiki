Hackfest? WAT U SAY?
=====================
So yeah. Jordan had this awesome idea to do a hackfest at DevOps Days Mt. View in June to get fpm totally cloud ready, elastically scalable, and highly available, it is going to revolutionize package management with greater efficiencies by focusing on core competencies to achieve maximum synergy.
Awesome idea so let's use this page as a place to jot ideas down before then.

# beer
Screw the pretentious "homebrew" label. We like BEER. And the only appropriate repository for an "effing package manager" is beer.

Main goal is that it works as smoothly as homebrew does. Possible ideas are JSON descriptors for specific platforms i.e:

```json
{"name":"curl",
  "version":"7.2",
  "deps":{
  	"deb":["somepackage-dev","someotherpackage-dev"],
  	"rpm":["somepackage-devel","someotherpackage-devel"]
  	},
  "other_shit":"here"
}
```

# ability to pass options to post/pre-inst
Someone asked the other day about a way to customize the postinst in debian. Obviously -e allows that on RPM because the spec file is monolithic. But debian uses a postinst control file.

Anything else, add it here

# Review existing package builder tools

* homebrew
* gentoo ebuild
* freebsd ports
* debian's build system (is there one?)
* pkgsrc

I'd also want to quickly package an application from its definition

* read bundler (gemspec files)
* npm package.json
* maven files
* jarfiles
* also maybe create a maven plugin to target fpm to build packages of different types (using jruby/fpm?)

Figure out what we like, what sucks, what is missing. 