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
* **elongation** - 
* **euler_number_3d** -
* **equivalent_diameter** - μm.
* **feret_shape_3d** -
* **flatness** -
* **shape_va3d** - 
* **orientation_phi** -
* **orientation_theta** -
