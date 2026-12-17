Python reconstruction solvers
=============================

.. versionadded:: 2.6

Implementations of SIRT and CGLS algorithms based on Python, NumPy and
:class:`astra.optomo.OpTomo` for forward projection and backprojection. They keep the
reconstruction and working arrays in host memory. With a 3D CUDA projector, this allows
you to reconstruct data larger than GPU memory.

Pass the projection data as a NumPy array with its original dimensions. For
example, given a 3D projector ID and a sinogram of shape
``(det_row_count, n_angles, det_col_count)``:

.. code-block:: python

   import astra

   W = astra.OpTomo(projector_id)
   reconstruction = astra.solvers.SIRT(W, sinogram, n_iterations=20, min_constraint=0)

To use CGLS with the same data:

.. code-block:: python

   reconstruction = astra.solvers.CGLS(W, sinogram, n_iterations=20)

.. automodule:: astra.solvers
    :members: SIRT, CGLS
