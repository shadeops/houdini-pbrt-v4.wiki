The base ROP settings, shown below, has a handful of commonly used parameters however not every option is exposed by default.

[[/imgs/pbrt_rop.png|PBRT ROP]]

To access a particular class's full parameter set you can create a VOP Node version which exposes everything then link it to the ROP.  Once linked, the VOPs parameters will be used instead of the ROPs.

[[/imgs/integrator_vop.png|Integrator VOP]]

This is an instance of the pbrt_integrator_mtl VOP.

[[/imgs/custom_integrator_rop.png|Integrator ROP]]

Here is the ROP linked to that pbrt_integrator_mtl VOP.


