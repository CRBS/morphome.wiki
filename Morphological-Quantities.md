This page contains descriptions of the metrics output to organelle-specific CSV files by morphome.

Links for quick navigation: 

[Generic Metrics](#generic-metrics)  

[Nucleus Specific Metrics](#nucleus-specific-metrics)  

[Mitochondrion Specific Metrics](#mitochondrion-specific-metrics)  


***


## Generic Metrics

The following metrics are quantified and reported for **all** organelles directly from the remeshed and smoothed surface:

* **surface_area** - The surface area of the remeshed/smoothed mesh. Reported in μm2.
* **volume** - The volume enclosed by the remeshed/smoothed mesh. Reported in μm3.
* **sav_ratio** - The surface area to volume ratio, equivalent to surface_area / volume.
* **sphericity** - A measure of how spherical the mesh is. This value ranges from 0 to 1, where a value of 1 corresponds to a perfect sphere. Uses the equation found here: [https://en.wikipedia.org/wiki/Sphericity](https://en.wikipedia.org/wiki/Sphericity)

The following metrics are quantified and reported for **all** organelles from a binary label stack computed from the remeshed and smoothed surface:

* **anisotropy** - One minus the ratio of the smallest to the largest eigenvalue of the covariance matrix. Measures an object's deviation from a spherical shape.
* **centroid_x** - X coordinate of the center of gravity. Reported in μm.
* **centroid_y** - Y coordinate of the center of gravity. Reported in μm.
* **centroid_z** - Z coordinate of the center of gravity. Reported in μm.
* **crofton_perimeter** - For each of the 8 InterceptI measures, VarDiameterI is the product of InterceptI with the distance between interception points. The Crofton perimeter is the average of those 8 VarDiameter measures. Reported in μm.
* **elongation** - The ratio of the medium to the largest eigenvalue of the covariance matrix. Elongated objects will have small values close to 0.
* **euler_number_3d** - One minus the number of holes in the 3D object.
* **equivalent_diameter** - Equivalent spherical diameter. Reported in μm.
* **feret_shape_3d** - Feret shape factor is defined as D/d, where d is the minimum Feret diameter and D is the maximum Feret diameter in the orthogonal direction (90 deg from the minimum Feret diameter). Feret measures rely on sampling in a distribution of different directions (31 directions by default).
* **flatness** - The ratio of the smallest to the medium eigenvalue of the covariance matrix. Flat objects have small values close to 0.
* **shape_va3d** - A shape factor that is equal to one for a perfect sphere. The exact equation is given in Amira's help files, under the 'Module: Label Analysis' page.
* **orientation_phi** - Phi orientation of the particle in degrees [0,+90], computed with the inertia moments.
* **orientation_theta** - Theta orientation of the particle in degrees [-180,180], computed with the inertia moments. 

## Nucleus Specific Metrics

## Mitochondrion Specific Metrics
