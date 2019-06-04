The **&lt;elasticity&gt;** context is for input specific for Elasticity applications. It can have the following sub-contexts:

### &lt;isotropic&gt;

Use this to define a isotropic material property.

Attributes:
- _set_ - The topology set to apply the material property to.
- _E_ - Youngs modulus. Ignored if the &lt;stiffness&gt; sub-context is used.
- _nu_ - Poisson's ratio
- _rho_ - Mass density
- _alpha_ - Thermal expansion coefficient. Ignored if the **&lt;thermalexpansion&gt;** sub-context is used.
- _cp_ - Specific heat capacity. Ignored if the **&lt;heatcapacity&gt;** sub-context is used.
- _kappa_ - Thermal conductivity. Ignored if the **&lt;conductivity&gt;** sub-context is used.

Value: Any combination of the following sub-context:
- **&lt;stiffness&gt;** - Spatial function describing the Young's modulus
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
### &lt;bodyforce&gt;
### &lt;boundaryforce&gt;
### &lt;dualfield&gt;
### &lt;temperature&gt;
### &lt;initialtemperature&gt;
### &lt;gravity&gt;
### &lt;localsystem&gt;
### &lt;stabilisation&gt;
