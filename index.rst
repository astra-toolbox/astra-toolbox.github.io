The ASTRA Toolbox
=================

.. image:: images/github-stars-shield.svg
   :target: https://github.com/astra-toolbox/astra-toolbox

.. image:: images/conda-downloads-shield.svg
   :target: https://anaconda.org/search?q=astra-toolbox

.. image:: images/pypi-downloads-shield.svg
   :target: https://pypi.org/project/astra-toolbox/

.. image:: images/license-shield.svg

The ASTRA Toolbox is a Python and MATLAB toolbox of high-performance GPU primitives for
2D and 3D tomography. Its features include:

* Support for 2D parallel and fan beam, as well as 3D parallel and cone beam geometries
  with highly flexible source/detector positioning.

* A number of 2D and 3D reconstruction algorithms, including FBP, SIRT, SART, CGLS.

* GPU-accelerated forward and backward projection operations that are directly callable
  from Python and MATLAB to enable building new algorithms.

* Automatic splitting of data when it doesn't fit in GPU memory, and support for using
  multiple GPUs simultaneously.

* Zero-copy (GPU) data exchange with different Python libraries (NumPy, PyTorch, CuPy, JAX).

The source code of the ASTRA Toolbox is available on `GitHub <https://github.com/astra-toolbox/astra-toolbox>`_.


Install
-------

.. tabs::
   .. group-tab:: Python (conda)
       .. code-block:: bash

         conda install -c astra-toolbox -c nvidia astra-toolbox

      .. warning::
         CUDA 13 packages no longer support GTX 9* and 10* GPUs. Make sure to use CUDA 12 packages for them.

   .. group-tab:: Python (conda-forge)
      .. code-block:: bash

         conda install -c conda-forge astra-toolbox

      .. warning::
         CUDA 13 packages no longer support GTX 9* and 10* GPUs. Make sure to use CUDA 12 packages for them.

   .. group-tab:: Python (pip)
      .. code-block:: bash

         pip install astra-toolbox

   .. group-tab:: MATLAB

      On Windows, we provide precompiled binaries on the `downloads page <downloads/index.html>`_.
      Build from source on `Linux <docs/install.html#linux-from-source>`_ or
      `macOS <docs/install.html#macos-from-source>`_.


Latest News
-----------

2026-12-17: Version 2.6.0
~~~~~~~~~~~~~~~~~~~~~~~~~
* Speed up all 3D operations by a factor of 2-3 for medium to large data (excluding
  data transfers to and from the GPU).
* Reduce memory consumption of all 3D operations by approximately the size of the input
  data (typically around 30%).
* Fix performance regression in large-scale 3D FP (appeared in version 2.4.0).
* Fix memory estimation with externally allocated GPU tensors. This enables automatic
  splitting of such data when it doesn't fit in GPU memory.
* Fix FDK overwriting externally allocated GPU inputs.
* Fix incorrect weighting in ``SART_CUDA`` algorithm.
* Add ``projection_shape`` and ``volume_shape`` utility functions to ``astra.projector``
  and ``astra.projector3d``.
* Add packages for Python 3.15, drop Python 3.10 packages
* Deprecate various legacy functionalities that will be removed in ASTRA 3.0 release
  next year:

  - Using SciPy solvers with ``opTomo`` (use ``astra.scipy.ProjectionOperator`` instead)
  - Python plugin support (use ``astra.solvers`` for implementations of SIRT and CGLS that
    work with data larger than GPU memory)
  - ``astra.matlab`` (use the corresponding astra submodules directly)
  - ``astra.add_noise_to_sino`` (use ``astra.legacy_add_noise_to_sino`` for
    reproducibility)
  - ``UseMinConstraint`` and ``UseMaxConstraint`` options (use ``MinConstraint``
    and ``MaxConstraint`` directly)

`>>> More news <news.html>`_
~~~~~~~~~~~~~~~~~~~~~~~~~~~~


References
----------

If you use the ASTRA Toolbox for your research, we would appreciate it if you would refer to the following papers:

* W\. van Aarle, W. J. Palenstijn, J. Cant, E. Janssens, F. Bleichrodt, A. Dabravolski, J. De Beenhouwer, K. J. Batenburg, and J. Sijbers, "Fast and Flexible X-ray Tomography Using the ASTRA Toolbox", *Optics Express*, 24(22), 25129-25147, (2016), http://dx.doi.org/10.1364/OE.24.025129

* W\. van Aarle, W. J. Palenstijn, J. De Beenhouwer, T. Altantzis, S. Bals, K. J. Batenburg, and J. Sijbers, "The ASTRA Toolbox: A platform for advanced algorithm development in electron tomography", *Ultramicroscopy*, 157, 35–47, (2015), http://dx.doi.org/10.1016/j.ultramic.2015.05.002

Additionally, if you use parallel beam GPU code, we would appreciate it if you would refer to the following paper:

* W\. J. Palenstijn, K. J. Batenburg, and J. Sijbers, "Performance improvements for iterative electron tomography reconstruction using graphics processing units (GPUs)", *Journal of Structural Biology*, vol. 176, issue 2, pp. 250-253, 2011, http://dx.doi.org/10.1016/j.jsb.2011.07.017

License
-------

The ASTRA Toolbox is open source under the GPLv3 license.

Contact
-------

* General questions and discussions: https://github.com/astra-toolbox/astra-toolbox/discussions

* Bug reports and feature requests: https://github.com/astra-toolbox/astra-toolbox/issues

* Email: astra@astra-toolbox.com

Copyright
---------

2010-2025, iMinds-Vision Lab, University of Antwerp http://visielab.uantwerpen.be/

2014-2025, CWI, Amsterdam  http://www.cwi.nl/


.. toctree::
   :maxdepth: 1
   :hidden:

   news
   downloads/index
   docs/index
   apiref/index
