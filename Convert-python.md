This is mostly a stub.

You can most trivially use a python package with fpm by doing:

    python setup.py bdist

This will generate a binary dist tarball that you could normally do 'tar -C / -zxf your-thing.tar.gz' and it would effectively install it.

Instead of that, convert with fpm using:

    mkdir pyconv
    tar -C pyconv -zxf your-bdist-tarball.tar.gz
    fpm -s dir -t rpm -C pyconv -n packagename -v packageversion .

Alternately, you could converting this script to use fpm:

<https://github.com/jordansissel/python-packaging/blob/master/python2deb.sh>