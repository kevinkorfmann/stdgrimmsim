.. _sec_installation:

============
Installation
============

``stdgrimmsim`` requires Python 3.10 or later, and is installed from PyPI with
pip. It is not on conda-forge.

.. _sec_installation_requirements:

************
Requirements
************

The Python dependencies (``msprime``, ``tskit``, ``pyslim`` and a few
others) are installed automatically.

.. _sec_installation_pip:
.. _sec_installation_conda:

***
Pip
***

Install the latest release with::

    $ python -m pip install stdgrimmsim

or, for the development version, clone the
`repository <https://github.com/kevinkorfmann/stdgrimmsim>`__ and run
``python -m pip install .`` from its root.

To upgrade an installation to the latest release::

    $ python -m pip install --upgrade stdgrimmsim

.. _sec_installation_running_cli:

Then try it out::

    $ stdgrimmsim --version
    $ stdgrimmsim ZweBerg -d BlackForest_1D12 -L 100000 -o dwarves.trees BlackForest:10

If the ``stdgrimmsim`` command is not on your path, ``python -m stdgrimmsim`` does the
same thing.

****
SLiM
****

The default simulation engine, msprime, is installed with the package.
Forwards-time simulations, and simulations with selection, need
`SLiM <https://messerlab.org/slim/>`__, which is installed separately.
``stdgrimmsim`` supports SLiM version 5.0 or later, and earlier than 6.0. It can
be installed with ``conda install -c conda-forge "slim>=5,<6"``, or built
from source, as described in the
`SLiM manual <http://benhaller.com/slim/SLiM_Manual.pdf>`__.

If the ``slim`` program is not on your path, or is a different version, give
the path to the right one with the ``--slim-path`` option or the ``SLIM``
environment variable.

.. note::

    ``stdgrimmsim`` needs a version of ``pyslim`` earlier than 1.2, which pip
    takes care of. pyslim 1.2 reads the files of the SLiM version after the
    one that ``stdgrimmsim`` writes scripts for; with it, releases of ``stdgrimmsim``
    up to 0.1 fail in the SLiM engine with
    ``KeyError: 'SLiM_mutation_list'``. Upgrading ``stdgrimmsim`` fixes that.

*****
Cache
*****

Downloaded data is kept in a cache directory, which can be changed with the
``--cache-dir`` option or the ``STDGRIMMSIM_CACHE`` environment variable. The species
of this catalog have no genetic maps or annotations to download, so the
cache is only used if you add your own.
