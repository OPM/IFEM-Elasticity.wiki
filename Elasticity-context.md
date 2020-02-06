The **&lt;elasticity&gt;** context is for input specific for Elasticity applications. It can have the following sub-contexts:

### &lt;isotropic&gt;

Use this to define a isotropic material property.

Attributes:
- _set_ - The topology set to apply the material property to.
- _E_ - Youngs modulus. Ignored if the **&lt;stiffness&gt;** sub-context is used.
- _nu_ - Poisson's ratio. Ignored if the **&lt;poisson&gt;** sub-context is used.
- _rho_ - Mass density. Ignored if the **&lt;density&gt;** sub-context is used.
- _alpha_ - Thermal expansion coefficient. Ignored if the **&lt;thermalexpansion&gt;** sub-context is used.
- _cp_ - Specific heat capacity. Ignored if the **&lt;heatcapacity&gt;** sub-context is used.
- _kappa_ - Thermal conductivity. Ignored if the **&lt;conductivity&gt;** sub-context is used.

Value: Any combination of the following sub-context:
- **&lt;stiffness&gt;** - Spatial function describing the Young's modulus
  - Attribute: _type_ - Function type
  - Value: Function definition depending on the chosen _type_
- **&lt;poisson&gt;** - Spatial function describing the Poisson's ratio
  - Attribute: _type_ - Function type
  - Value: Function definition depending on the chosen _type_
- **&lt;density&gt;** - Spatial function describing the mass density
  - Attribute: _type_ - Function type
  - Value: Function definition depending on the chosen _type_
- **&lt;thermalexpansion&gt;** - Temporal function describing the thermal expansion
  - Attribute: _type_ - Function type
  - Value: Function definition depending on the chosen _type_
- **&lt;heatcapacity&gt;** - Temporal function describing the specific head capacity
  - Attribute: _type_ - Function type
  - Value: Function definition depending on the chosen _type_
- **&lt;conductivity&gt;** - Temporal function describing the thermal conductivity
  - Attribute: _type_ - Function type
  - Value: Function definition depending on the chosen _type_

### &lt;texturematerial&gt;

Use this to define a material property from a texture mapping from file.

Attributes:
- _set_ - The topology set to apply the material property to.
- _file_ - Name of png-file with texture mapping as an RGB image.

Value: Multiple entries of the following sub-context, each one defining a constant material property:
- **&lt;range&gt;** - Definition of a constant material region
  - Attributes: _min_ and _max_ - Range of the color value defining this material region.
    In addition, all the **&lt;isotropic&gt;** attributes may be specified here to define the actual properties
  - Value: Same as for the **&lt;isotropic&gt;** context.

### &lt;bodyforce&gt;

Use this to define a body force for the elasticity problem.

Attributes:
- _set_ - The topology set to apply this body force to.
- _type_ - The type of the body force specification (either "constant" or "expression").

Value: The constant or expression function vector in accordance with the given type, defining the body force vector.

See the [expression functions](https://github.com/OPM/IFEM/wiki/Expression-functions) page for the symbolic expression syntax.

### &lt;boundaryforce&gt;

Use this to specify a boundary for which to calculate reaction force resultant.

Attributes:
- _set_ - The topology set defining the boundary to consider.

Value: None

### &lt;dualfield&gt;

Use this to specify extraction functions for Variationally Consistent Postprocessing (VCP).

Attributes:
- _patch_ - One-based index of the patch that this extraction function is defined on.
- _comp_ - Component index (one-based) to perform VCP for.
- _X0_ - Cartesion coordinates of cross section origin or stress reference point.
- _X1_, _X2_ - Lower left and upper right corners of stress extraction function domain.
- _u0_, _v0_, _z0_ - Parametric coordinates of stress reference point.
- _normal_ - Normal vector of cross section.
- _depth_ - Depth of the extraction function domain, in opposite direction of the normal vector.
- _width_ - Width of the extraction function domain.
- _XZp_ - Point in the local XZ-plane of the cross section for 3D problems.
- _weight_ - Weighting factor of this extraction function in goal-oriented adaptive simulations.
- _eps_ - Geometry tolerance.

Value: None

### &lt;temperature&gt;

Use this to define a temperature field for calculation of temperature strains.

Attributes:
- _type_ - The type of the temperature field specification (either "constant" or "expression").

Value: The constant or expression function vector in accordance with the given type, defining the temperature field.

See the [expression functions](https://github.com/OPM/IFEM/wiki/Expression-functions) page for the symbolic expression syntax.

### &lt;initialtemperature&gt;

Use this to define an initial temperature field for calculation of initial temperature strains.

Attributes: Same as for **&lt;temperature&gt;** context.

Value: Same as for **&lt;temperature&gt;** context.

### &lt;gravity&gt;

Use this to specify the gravity vector to be used for calculation of gravitation forces.

Attributes:
- _x_ - Global X-component of the gravity vector.
- _x_ - Global Y-component of the gravity vector.
- _x_ - Global Z-component of the gravity vector.

Value: None

### &lt;localsystem&gt;

Use this to specify a local axis system for stress calculation.

Attributes: None

Value: One of the following sub-contexts:
- **&lt;cylindricz&gt;** - Cylindric coordinate system along the global Z-axis
  - Attribute: None
  - Value: None
- **&lt;cylinder+sphere&gt;** - Cylindric coordinate system along the global Z-axis combined with a spherical one
  - Attribute: _H_ - Height of the cylinder, i.e., for all points whose global Z-coordinate is larger than _H_,
               a spherical coordinate system is used, for all other points a cylindric system is used.
  - Value: None

### &lt;stabilization&gt;

Use this to specify stabilization for immersed boundary calculations.

Attributes:
- _gamma_ - Stiffness scaling factor applied to the stabilization terms.

Value: None

### &lt;anasol&gt;

Use this to specify the analytical solution.

Attributes:
- _type_ - The type of the analytical solution specification ("expression", "fields", and several names
           each corresponding to some hard-coded solution fields)
- _file_ - Name of HDF5-file to read field values from in case _type_="fields"
- _file_basis_ - Name of field basis on the HDF5-file in case _type_="fields"
- _level_ - Time level on the HDF5-file to read field values from in case _type_="fields"

Value: Any of the following sub-contexts:
- **&lt;variables&gt;** - Variables definitions, in case _type_="expression"
- **&lt;stress&gt;** - Analytical stress field definitions

See the [expression functions](https://github.com/OPM/IFEM/wiki/Expression-functions) page for the symbolic expression syntax.
