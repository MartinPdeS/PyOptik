PyOptik
========

.. image:: https://raw.githubusercontent.com/MartinPdeS/PyOptik/HEAD/docs/images/logo.png
   :alt: PyOptik logo
   :width: 100%

A package for refractive index values.

|mps-docs| |mps-python|

Select a measured optical dataset or dispersion model, then evaluate refractive index
over a wavelength range. Use wavelength quantities with explicit units, check the
source validity range, and cite the dataset used in your calculation.

See the `usage guide <https://github.com/MartinPdeS/PyOptik/blob/HEAD/USAGE.rst>`__ for further examples and implementation details.

Installation
------------

|mps-pypi| |mps-downloads| |mps-pypi-release|

|mps-conda| |mps-conda-downloads| |mps-conda-release|

Requires Python ``>=3.10``.

.. code-block:: console

   $ python -m pip install PyOptik

Install from the ``martinpdes`` Conda channel:

.. code-block:: console

   $ conda install -c martinpdes pyoptik

For an editable source installation:

.. code-block:: console

   $ git clone https://github.com/MartinPdeS/PyOptik.git
   $ cd PyOptik
   $ python -m pip install -e .

Calculate silica dispersion
---------------------------

.. code-block:: python

   """
   Plot the Refractive Index of Optical Material: Silica
   =====================================================

   This module demonstrates the usage of the PyOptik library to calculate and plot the refractive index of the optical material Silica glass over a specified range of wavelengths.

   """

   # %%
   from TypedUnit import ureg
   from PyOptik import MaterialCatalog

   # Initialize the material with the Sellmeier model
   catalog = MaterialCatalog.from_snapshot()
   material = catalog.get("main/SiO2/Malitson").load()

   # Calculate refractive index at specific wavelengths
   RI = material.compute_refractive_index(wavelength=[1310, 1550] * ureg.nanometer)

   # Display calculated refractive indices at sample wavelengths
   material.plot()

.. figure:: https://raw.githubusercontent.com/MartinPdeS/PyOptik/HEAD/docs/source/_static/tutorials/silica_dispersion.png

   Wavelength dependence of the silica refractive index.

Documentation
-------------

Use the `PyOptik documentation <https://martinpdes.github.io/PyOptik/>`__ to work through
examples and look up the inputs and return values of individual functions.

Contributing
------------

|mps-ci| |mps-coverage|

Bug reports, worked examples, and documentation corrections are welcome.
To set up a development checkout and run the tests, follow the `contributing guide <https://github.com/MartinPdeS/PyOptik/blob/HEAD/CONTRIBUTING.md>`__.

Contact
-------

For questions, contact `Martin Poinsinet de Sivry-Houle <mailto:martin.poinsinet.de.sivry@gmail.com?subject=PyOptik>`__.

License
-------

See the `PyOptik license <https://github.com/MartinPdeS/PyOptik/blob/HEAD/LICENSE>`__ for terms of use.

.. |mps-python| image:: https://img.shields.io/pypi/pyversions/pyoptik.svg?style=flat&labelColor=282D35&logoColor=white&label=Python&logo=python&color=505E70
   :alt: Supported Python versions
   :target: https://pypi.org/project/pyoptik/

.. |mps-pypi| image:: https://img.shields.io/pypi/v/pyoptik.svg?style=flat&labelColor=282D35&logoColor=white&label=PyPI&logo=pypi&color=23679C
   :alt: PyPI version
   :target: https://pypi.org/project/pyoptik/

.. |mps-downloads| image:: https://img.shields.io/pypi/dm/pyoptik.svg?style=flat&labelColor=282D35&logoColor=white&label=PyPI+stats&logo=simpleanalytics&color=23679C
   :alt: Monthly PyPI downloads
   :target: https://pypistats.org/packages/pyoptik

.. |mps-pypi-release| image:: https://img.shields.io/badge/dynamic/xml?url=https%3A%2F%2Fpypi.org%2Frss%2Fproject%2Fpyoptik%2Freleases.xml&query=substring%28%2Frss%2Fchannel%2Fitem%5B1%5D%2FpubDate%2C+6%2C+11%29&style=flat&labelColor=282D35&logoColor=white&label=PyPI+release&logo=pypi&color=23679C
   :alt: Latest PyPI release date
   :target: https://pypi.org/project/pyoptik/#history

.. |mps-docs| image:: https://img.shields.io/github/actions/workflow/status/MartinPdeS/PyOptik/deploy_documentation.yml?style=flat&labelColor=282D35&logoColor=white&label=Docs&logo=readthedocs
   :alt: Documentation
   :target: https://martinpdes.github.io/PyOptik/

.. |mps-ci| image:: https://img.shields.io/github/actions/workflow/status/MartinPdeS/PyOptik/tests.yml?style=flat&labelColor=282D35&logoColor=white&label=Tests&logo=githubactions
   :alt: Tests
   :target: https://github.com/MartinPdeS/PyOptik/actions/workflows/tests.yml

.. |mps-coverage| image:: https://img.shields.io/badge/dynamic/xml?url=https%3A%2F%2Fraw.githubusercontent.com%2FMartinPdeS%2FPyOptik%2Fpython-coverage-comment-action-data%2Fbadge.svg&query=%28%2F%2F%2A%5Blocal-name%28%29%3D%27text%27%5D%29%5Blast%28%29%5D%2Ftext%28%29&style=flat&labelColor=282D35&logoColor=white&label=Coverage&logo=codecov&color=505E70
   :alt: Test coverage
   :target: https://htmlpreview.github.io/?https://github.com/MartinPdeS/PyOptik/blob/python-coverage-comment-action-data/htmlcov/index.html

.. |mps-conda| image:: https://img.shields.io/conda/vn/martinpdes/pyoptik?style=flat&labelColor=282D35&logoColor=white&label=Conda&logo=anaconda&color=286A50
   :alt: Conda version
   :target: https://anaconda.org/martinpdes/pyoptik

.. |mps-conda-downloads| image:: https://img.shields.io/conda/dn/martinpdes/pyoptik?style=flat&labelColor=282D35&logoColor=white&label=Conda+total&logo=simpleanalytics&color=286A50
   :alt: Total Conda downloads
   :target: https://anaconda.org/martinpdes/pyoptik

.. |mps-conda-release| image:: https://img.shields.io/badge/dynamic/xml?url=https%3A%2F%2Fanaconda.org%2Fmartinpdes%2Fpyoptik%2Fbadges%2Flatest_release_relative_date.svg&query=%28%2F%2F%2A%5Blocal-name%28%29%3D%27text%27%5D%29%5Blast%28%29%5D%2Ftext%28%29&style=flat&labelColor=282D35&logoColor=white&label=Conda+release&logo=anaconda&color=286A50
   :alt: Latest Conda release
   :target: https://anaconda.org/martinpdes/pyoptik
