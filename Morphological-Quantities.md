This page contains descriptions of the metrics output to organelle-specific CSV files by morphome.

Links for quick navigation: 

* [Generic Metrics](#generic-metrics)  
* [Nucleus Specific Metrics](#nucleus-specific-metrics)  
* [Mitochondrion Specific Metrics](#mitochondrion-specific-metrics)  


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

* **n_folds** - The number of folds found on the nuclear surface. Folds are identified by finding large, contiguous regions of mesh triangles with highly positive values of the Shape Index. The Shape Index is a metric used to quantify the local shape of a surface, and ranges from values of -1 to +1, where highly negative values correspond to highly convex regions and highly positive values correspond to highly concave regions. For more information, see: [J. Koenderink and A. van Doorn, ``Surface shape and curvature scales,'' IVC, vol. 10, pp. 557-565, 1992. ](http://www.sciencedirect.com/science/article/pii/026288569290076F)
* **surface_area_fold** - The total surface area of the nucleus belonging to folded regions. Reported in μm2.
* **fold_area_ratio** - The ratio of folded to unfolded regions of the nuclear surface. Computed as: surface_area_fold / surface_area. 
* **volume_convex_hull** - The volume of the nuclear convex hull. The convex hull 3D shape with minimal volume that encloses all mesh vertices. For more information, see:  [https://en.wikipedia.org/wiki/Convex_hull](https://en.wikipedia.org/wiki/Convex_hull)
* **convex_hull_difference** - The difference of the nucleus volume from the convex hull volume.
* **willmore_energy** - A quantitative measure of how much a given surface deviates from a perfect sphere. The Willmore Energy is computed as the discrete integral of the square of the mean curvature minus the Gaussian curvature. Both Gaussian and mean curvature scalar fields are computed in Amira. A perfect sphere has a Willmore Energy of zero, and this value increases as the surface becomes more convoluted. Thus, folded nuclei would be expected to have higher Willmore Energy values. For more information, see: [https://en.wikipedia.org/wiki/Willmore_energy](https://en.wikipedia.org/wiki/Willmore_energy)

## Mitochondrion Specific Metrics  


* **n_branches** - Number of branches in the mitochondrion. Branches are identified from a central skeleton through the 3D object, generated using the TEASAR algorithm implementation in Amira. For more details, see: [Sato et al. "TEASAR: Tree-structure extraction algorithm for accurate and robust skeletons." Computer Graphics and Applications, 2000. Proceedings. The Eighth Pacific Conference on. IEEE, 2000.](http://ieeexplore.ieee.org/xpls/abs_all.jsp?arnumber=883951&tag=1)
* **total_length** - Sum length of all mitochondrion branches. Reported in μm.
* **n_nodes** - Total number of nodes in the mitochondrial skeleton.
* **n_intermediate_nodes** - Number of inner nodes in the skeleton. An intermediate node is defined as having exactly two incident segments. These should be relatively rare.
* **n_terminal_nodes** - Number of ending nodes in the skeleton. A terminal node is defined as having exactly one incident segment.
* **n_branching_nodes** - Number of branching nodes in the skeleton. A branching node is defined as having three or more incident segments.
* **n_isolated_nodes** - Number of isolated nodes in the skeleton. An isolated node is defined as having zero incident segments. These should not exist, and are indicative that something went wrong with the meshing and/or analysis.
* **branch_N_length** - Length of branch N, reported in μm.
* **branch_N_mean_radius** - For each Point in the branch segment N, a certain thickness can be associated with it according to the skeletonization procedure, which generated it. The skeletonization procedure extracts the thickness directly from the gray values using a user-specified threshold . In this case, therefore, the thickness is calculated as the average thickness across all the Points framing the Segment.
* **branch_N_orientation_theta** - Polar angle for the segment's orientation in spherical coordinates (see [http://en.wikipedia.org/wiki/Spherical_coordinates](http://en.wikipedia.org/wiki/Spherical_coordinates)). Theta represents the angle formed with the Z-axis and varies in the range [0, 90] degrees. The orientation is calculated using the segment's terminating nodes.
* **branch_N_orientation_phi** - Azimuthal angle of the segment's orientation in spherical coordinates. Phi is the angle in the xy plane, measured from the x-axis towards the y-axis in the range [0, 360[ degrees. The orientation is calculated using the segment's terminating nodes.

![Branched Mitochondrion](https://googledrive.com/host/0B5cNal5REZCfWHNZNV9YSHJqZGs/mitochondrion_branched.jpg)