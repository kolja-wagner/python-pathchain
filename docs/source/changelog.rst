Changelog
=========

v1.3.*
------
* Implementing additional :py:meth:`pathchain.Path.read_lines` and :py:meth:`pathchain.Path.write_lines`.


v1.2.*
------
* Implementing additional :py:meth:`pathchain.Path.sglob`, same as  :py:meth:`pathchain.Path.glob` but returns a sorted list.

v1.1.*
------
* Implementing additional :py:meth:`pathchain.Path.pipe` similar to the pipe mechanism of `pandas.DataFrame <https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.pipe.html>`_.

v1.0.*
------
Implementing a chainable replacement for :py:class:`python:pathlib.Path`

* create a subclass and overwrite methods returning :py:class:`None`
    * implement :py:meth:`pathchain.Path.mkdir`
    * implement :py:meth:`pathchain.Path.rmdir`
    * implement :py:meth:`pathchain.Path.chmod`
    * implement :py:meth:`pathchain.Path.touch`
    * implement :py:meth:`pathchain.Path.rename`
    * implement :py:meth:`pathchain.Path.replace`
    * implement :py:meth:`pathchain.Path.symlink_to`
    * implement :py:meth:`pathchain.Path.hardlink_to`
    * implement :py:meth:`pathchain.Path.unlink`
    * implement :py:meth:`pathchain.Path.write_text`
    * implement :py:meth:`pathchain.Path.write_bytes`
    
* implement additional method:
    * implement :py:meth:`pathchain.Path.assert_exists`

* setup as package
   * make package installable with setuptools
   * setup basic pytest
   * setup documentation with sphinx

