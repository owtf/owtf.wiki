New replacement for **Python**'s `Cookie.py`: (thanks @sashahart!):

This module has several features some of which are listed below:

Features
--------

* Rendering according to the excellent new **RFC 6265**
  (rather than using a unique ad hoc format inconsistently relating to
  unrealistic, very old **RFCs** which everyone ignored). 
* Uses URL encoding to represent ***non-ASCII*** by default, like many other languages' libraries
* Liberal parsing, incorporating many complaints about `Cookie.py` barfing
  on common cookie formats which can be reliably parsed (e.g. search 'cookie'
  on the Python issue tracker)
* Well-documented code, with chapter and verse from **RFCs**
  (rather than arbitrary, undocumented decisions and huge tables of magic
  values, as you see in `Cookie.py`).
* Test coverage at 100%, with a much more comprehensive test suite
  than `Cookie.py`
* Single-source compatible with the following **Python** versions:
  2.6, 2.7, 3.2, 3.3 and PyPy (2.7).
* Cleaner, less surprising API:

```python
    # old Cookie.py - this code is all directly from its docstring
    >>> from Cookie import SmartCookie
    >>> C = SmartCookie()
    >>> # n.b. it's "smart" because it automatically pickles Python objects,
    >>> # which is actually quite stupid for security reasons!
    >>> C["rocky"] = "road"
    >>> C["rocky"]["path"] = "/cookie"
    >>> # So C["rocky"] is a string, except when it's a dict...
    >>> # and why do I have to write [""] to access a fixed set of attrs?
    >>> # Look at the atrocious way I render out a request header:
    >>> C.output(attrs=[], header="Cookie:")
    'Cookie: rocky=road'
```

```python
    # new cookies.py
    >>> from cookies import Cookies, Cookie
    >>> cookies = Cookies(rocky='road')
    >>> # Can also write explicitly: cookies['rocky'] = Cookie['road']
    >>> cookies['rocky'].path = "/cookie"
    >>> cookies.render_request()
    'rocky=road'
```

* Friendly to customization, extension, and reuse of its parts.
  Unlike `Cookie.py`, it doesn't lock all implementation inside its own classes
  (forcing you to write ugly wrappers as **Django**)

Things this is not meant to do
------------------------------
While this is intended to be a good module for handling cookies, it does not
even try to do any of the following:

* Maintain backward compatibility with `Cookie.py`, which would mean
  inheriting its confusions and bugs
* Implement **RFCs 2109** or **2965**, which have always been ignored by almost
  everyone and are now obsolete as well
* Provide a means to store pickled Python objects in cookie values
  (that's a big security hole)