OpTomo class: the :mod:`optomo` module
==============================================

.. deprecated:: 2.6

   Using SciPy solvers with ``opTomo`` (use :class:`astra.scipy.ProjectionOperator` instead)

For :doc:`solvers`, continue to use ``astra.OpTomo``. Its ``FP`` and ``BP`` methods
accept arrays with the volume and projection dimensions of the projector.

.. code-block:: python

   W = astra.OpTomo(projector_id)
   sinogram = W.FP(volume)
   backprojection = W.BP(sinogram)

.. py:module:: astra.optomo

.. py:class:: OpTomo(proj_id)

   Wrap a 2D or 3D ASTRA projector as an operator. The attributes ``vshape`` and
   ``sshape`` give the volume and projection shapes, respectively.

   .. automethod:: FP

   .. automethod:: BP

   .. automethod:: reconstruct

.. autoclass:: OpTomoTranspose
    :members:

