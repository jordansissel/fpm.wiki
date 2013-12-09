# Perl Packaging With FPM

## Simple Example
`fpm -t deb -s cpan Fennec`

The previous example will download Fennec from CPAN and build a Debian package of the Fennec Perl module locally. 

FPM, by default, believes the following to be true:

1. That your local Perl lib path will be the target Perl lib path
2. That you want the package name to be prefixed with the word perl
3. That the dependencies from CPAN are valid and that the naming scheme for those dependencies are prefixed with perl