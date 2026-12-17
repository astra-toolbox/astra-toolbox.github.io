SciPy projection operator
=========================

.. versionadded:: 2.6

Use ``ProjectionOperator`` with solvers from ``scipy.sparse.linalg``. It wraps a
2D or 3D ASTRA projector as a linear operator. The input and output are vectors.
Use ``ravel()`` to pass a sinogram to the solver and ``reshape()`` to recover the
volume dimensions.

.. code-block:: python

   import astra
   import numpy as np
   from astra.scipy import ProjectionOperator
   from scipy.sparse.linalg import lsqr

   angles = np.linspace(0, np.pi, 90, endpoint=False)
   proj_geom = astra.create_proj_geom('parallel', 1.0, 96, angles)
   vol_geom = astra.create_vol_geom(64, 64)
   projector_id = astra.create_projector('linear', proj_geom, vol_geom)
   phantom_id, phantom = astra.data2d.shepp_logan(vol_geom)

   W = ProjectionOperator(projector_id)
   sinogram = (W @ phantom.ravel()).reshape(W.sshape)
   result = lsqr(W, sinogram.ravel(), iter_lim=50)
   reconstruction = result[0].reshape(W.vshape)

   astra.data2d.delete(phantom_id)
   astra.projector.delete(projector_id)

.. py:module:: astra.scipy

.. py:class:: ProjectionOperator(proj_id)

   A ``scipy.sparse.linalg.LinearOperator`` with one row per detector measurement
   and one column per volume element. Keep the projector alive while using the
   operator. Use ``W @ x`` for forward projection and ``W.T @ y`` for backprojection.

   :param int proj_id: ASTRA projector ID.

   ``W.vshape`` and ``W.sshape`` give the original volume and projection shapes,
   respectively. The operator shape is ``(W.ssize, W.vsize)``, where each size is
   the product of the corresponding shape dimensions.
