# Python2 to 3 transition  

At this page Python2 to 3 transition will be documented.
Logs of code conversion structured in the following order:

**Folder path in repository** (link to specific folder) | File name

    # python2
    Original Python2 code

    # python3
    Converted code to Python3

***


[src/python/Utils](https://github.com/dmwm/WMCore/tree/master/src/python/Utils) | ExtendedUnitTestCase.py

    # python2
    rdict = {}
    for key, val in rdict.iteritems():

    # python3
    rdict = {}
    for key, val in rdict.items():