WMCore code conversion started.

basestring fix applied to WMCore/src/python folder, converts basestring to str.

Example of styles:

python2

       if isinstance(status, basestring):

python3

       if isinstance(status, str):


basestring - on the first look it appears simple syntax changes, but in real life it is harmful in most cases for the code.