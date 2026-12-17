Installation instructions
=========================

Windows/Linux, using conda for Python packages
----------------------------------------------

Requirements: `conda <https://conda.io/>`__ Python environment, with 64-bit Python 3.11-3.15.

.. warning::
   CUDA 13 packages no longer support GTX 9* and 10* GPUs. Make sure to use CUDA 12
   packages for them.

We provide packages for the ASTRA Toolbox in the ``astra-toolbox`` channel for the conda package
manager. We depend on CUDA packages available from the ``nvidia`` channel. To install ASTRA into
the current conda environment, run:

.. code-block:: bash

   conda install -c astra-toolbox -c nvidia astra-toolbox

We also support ASTRA Toolbox distribution in the `conda-forge <https://conda-forge.org/>`__
channel. It may be less up-to-date than the main channel, but it includes builds for
Linux on ARM and macOS on Apple Silicon (CPU-only functionality):

.. code-block:: bash

   conda install -c conda-forge astra-toolbox

CPU-only builds (no GPU acceleration and CUDA dependencies, 2D algorithms only) can be
installed from conda-forge using:

.. code-block:: bash

   conda install -c conda-forge astra-toolbox=*=py*


Windows/Linux, using pip for Python packages
--------------------------------------------

Requirements: Python environment with 64-bit Python 3.11-3.15.

.. code-block:: bash

   pip install astra-toolbox

Note that, unlike our conda packages, we only provide PyPI packages for
a single reasonably recent version of the CUDA Toolkit. These packages depend on the PyPI CUDA distribution
provided by NVIDIA.


Windows, binary
---------------

Download and unpack the `.zip` archive for the desired version from the :doc:`/downloads/index`.
Add the ``mex\`` and ``tools\`` subdirectories to your MATLAB path, or install the Python wheel
using pip. We require the Microsoft Visual Studio 2017 redistributable package. If this is not
already installed on your system, it is included as vc_redist.x64.exe in the ASTRA zip file.


Linux, from source
------------------

Requirements: automake, libtool, g++ (7 or higher), CUDA (11.0 or higher)

Build dependencies can be obtained via the OS package manager or via conda. For example, a conda
environment with a full set of dependencies can be created with:

.. code-block:: bash

   conda create -n astra-build automake libtool gxx cuda-minimal-build libcufft-dev python pip cython scipy -c conda-forge

You can then do ``conda activate astra-build`` and use ``--with-cuda=$CONDA_PREFIX`` in the build
configuration.

For MATLAB
^^^^^^^^^^

Additional requirements: MATLAB (R2012a or higher)

.. code-block:: bash

   cd build/linux
   ./autogen.sh
   ./configure --with-cuda=/usr/local/cuda \
               --with-matlab=/usr/local/MATLAB/R2012a \
               --prefix=$HOME/astra \
               --with-install-type=module
   make
   make install

Add $HOME/astra/matlab and its subdirectories (tools, mex) to your MATLAB path.

If you want to build the Octave interface instead of the MATLAB interface, specify
``--enable-octave`` instead of ``--with-matlab=...``. The Octave files will be installed into
``$HOME/astra/octave``. On some Linux distributions building the ASTRA Octave interface will require
the Octave development package to be installed (e.g., liboctave-dev on Ubuntu).

.. note ::
   Each MATLAB version only supports a specific range of g++ versions. Despite this, if
   you have a newer g++ and if you get errors related to missing GLIBCXX_3.4.xx symbols,
   it is often possible to work around this requirement by deleting the version of
   libstdc++ supplied by MATLAB in MATLAB_PATH/bin/glnx86 or MATLAB_PATH/bin/glnxa64
   (at your own risk), or setting ``LD_PRELOAD=/usr/lib64/libstdc++.so.6`` (or similar)
   when starting MATLAB.

For Python
^^^^^^^^^^

Additional requirements: Python (3.x), pip, setuptools, Cython, SciPy

.. code-block:: bash

   cd build/linux
   ./autogen.sh
   ./configure --with-cuda=/usr/local/cuda \
               --with-python \
               --with-install-type=module
   make
   make install

This will install ASTRA into your current Python environment.

As a C++ library
^^^^^^^^^^^^^^^^

.. code-block:: bash

   cd build/linux
   ./autogen.sh
   ./configure --with-cuda=/usr/local/cuda
   make
   make install-dev

This will install the ASTRA library and C++ headers.


macOS, from source
------------------

Install Xcode and use the Homebrew package manager to install libtool, autoconf, automake.

For MATLAB
^^^^^^^^^^

.. code-block:: bash

   cd build/linux
   ./autogen.sh
   ./configure \
     --with-matlab=/Applications/MATLAB_R2026a.app \
     --prefix=$HOME/astra \
     --with-install-type=module
   make
   make install


For Python
^^^^^^^^^^

Note that macOS (Apple Silicon) packages are available from `conda-forge
<https://conda-forge.org/>`__ distribution of ASTRA.

Additional requirements: Python (3.x), pip, setuptools, Cython, SciPy

.. code-block:: bash

   cd build/linux
   ./autogen.sh
   ./configure \
      --with-python=python3 \
      --with-install-type=module
   make
   make install


Windows, from source using Visual Studio
----------------------------------------

Requirements: Visual Studio with the "Desktop development with C++" workload, the
Windows SDK, CUDA (11.0 or higher), MATLAB (R2012a or higher) and/or Python 3.x
with setuptools, Cython and SciPy.

The batch scripts in ``build\msvc`` default to Visual Studio 2022 and Windows SDK
10.0.26100.0. Set ``B_VCVARS_PATH`` and ``B_WINSDK_VERSION`` in ``build_env.bat``
to match your installation.

Using the Visual Studio IDE:
^^^^^^^^^^^^^^^^^^^^^^^^^^^^

1. Set the environment variable MATLAB_ROOT to your MATLAB install
   location.
2. Open ``build\msvc\astra.sln`` in Visual Studio.
3. Select the appropriate solution configuration (typically Release_CUDA|x64).
4. Build the solution.
5. Install by copying AstraCuda64.dll and all .mexw64 files from
   ``build\msvc\bin\x64\Release_CUDA`` and the entire ``matlab\tools`` directory to a
   directory to be added to your MATLAB path.

Using .bat scripts in ``build\msvc``:
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

1. Edit build_env.bat and set up the correct library versions and paths.

2. -  For MATLAB: Run build_matlab.bat. The .dll and .mexw64 files will be in
      ``build\msvc\bin\x64\Release_CUDA``.
   -  For Python: Run build_python3.bat. This will produce a wheel file in the ``python\dist``
      directory, which can be installed using pip.


Building conda packages
-----------------------

Linux
^^^^^

Requirements: `podman <https://github.com/containers/podman>`__ and `buildah <https://github.com/containers/buildah>`__.

1. Change to `astra-toolbox/build/containers/podman` directory
2. Build the desired container images by running the `setup*.sh` scripts
3. Run `./release.sh`

Windows
^^^^^^^

Requirements: conda-build, Git, the CUDA Toolkit and the Visual Studio Build Tools
with the Desktop development with C++ workload. The Windows conda recipes use:

* CUDA 11 and 12: `Visual Studio 2017 <https://community.chocolatey.org/packages/visualstudio2017community>`__
  with `Build Tools <https://community.chocolatey.org/packages/visualstudio2017buildtools>`__,
  the `C++ workload <https://community.chocolatey.org/packages/visualstudio2017-workload-nativedesktop>`__
  and `Windows SDK 10.0.22621.2 <https://community.chocolatey.org/packages/windows-sdk-11-version-22H2-all>`__.
* CUDA 13: `Visual Studio 2022 <https://community.chocolatey.org/packages/visualstudio2022community>`__
  with `Build Tools <https://community.chocolatey.org/packages/visualstudio2022buildtools>`__,
  the `C++ workload <https://community.chocolatey.org/packages/visualstudio2022-workload-nativedesktop>`__
  and Windows SDK 10.0.26100.0.

1. Activate conda: ``C:\tools\miniconda3\condabin\activate.bat``
2. If necessary, activate the Visual Studio Build Tools for your CUDA version.
   For example, with Visual Studio 2022 and Windows SDK 10.0.26100.0:

.. code-block:: bat

   "C:\Program Files\Microsoft Visual Studio\2022\Community\VC\Auxiliary\Build\vcvarsall.bat" amd64 10.0.26100.0

3. Change to ``astra-toolbox\build\conda`` directory
4. Build libastra packages, skipping the testing phase:

.. code-block:: bat

   conda build -m libastra\win64_build_config.yaml -c nvidia --no-test libastra

5. Build and test astra-toolbox packages:

.. code-block:: bat

   conda build -m astra-toolbox\win64_build_config.yaml -c nvidia astra-toolbox

6. Test the previously built libastra packages:

.. code-block:: bat

   conda build -c nvidia --test C:\tools\miniconda3\conda-bld\win-64\libastra*.conda


Testing your installation
-------------------------

To test your ASTRA installation, run the following command in Python or MATLAB:

.. tabs::
  .. group-tab:: Python
    .. code-block:: python

       import astra
       astra.test()

  .. group-tab:: MATLAB
    .. code-block:: matlab

       astra_test
