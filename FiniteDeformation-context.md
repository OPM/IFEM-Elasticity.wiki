The **&lt;finitedeformation&gt;** context is for input specific for finite deformation applications (the **NonLinEl** app).
It can have the following sub-contexts:

### &lt;formulation&gt;

Use this to specify the nonlinear formulation to use.

Attributes: None

Value: Any of the following sub-contexts:

- **&lt;planestrain&gt;** - Use a plane strain formulation in 2D
- **&lt;axisymmetric&gt;** - Use an axi-symmetric formulation in 2D
- **&lt;linear&gt;** - Use a linear formulation (no equilibrium iterations)
- **&lt;totallagrange&gt;** - Use a Total Lagrange formulation
- **&lt;updatedlagrange&gt;** - Use an Updated Lagrange formulation
- **&lt;mixed&gt;** - Use a mixed formulation
  - Attribute: _type_ - type of mixed formuation, (`Qp/Pp-1`, `Qp/Qp-1`, `Fbar`)
  - Value: Order of the internal pressure field for types `Qp/Pp-1` and `Fbar`

### &lt;gravity&gt;

Use this to specify the gravity vector to be used for calculation of gravitation forces.

Attributes:
- _x_ - Global X-component of the gravity vector.
- _x_ - Global Y-component of the gravity vector.
- _x_ - Global Z-component of the gravity vector.

Value: None

### &lt;isotropic&gt;

Use this to define an isotropic material property.

Attributes:
- _set_ - The topology set to apply the material property to.
- _E_ - Youngs modulus. Ignored if the **&lt;stiffness&gt;** sub-context is used.
- _nu_ - Poisson's ratio. Ignored if the **&lt;poisson&gt;** sub-context is used.
- _rho_ - Mass density. Ignored if the **&lt;density&gt;** sub-context is used.
- _ver_ - Material version. The following values are recognized:
  - Negative or unspecified: Linear-elastic material model
  - 11 - 14 : Standard Neo-Hookean material model
  - 21 - 14 : Modified Neo-Hookean material model
  - Any other non-negative value is invalid

  The second digit of the _ver_ value defines the volumetric energy function $U(J)$:
  - 1 : $U(J) = \frac{1}{4}\lambda (J^2 - 1 - 2\ln(J))$
  - 2 : $U(J) = \frac{1}{2}\lambda (J-1)^2$
  - 3 : $U(J) = \frac{1}{2}\lambda \ln(J)^2$
  - 4 : $U(J) = 2\lambda (J - 1 - \ln(J))$

  where &lambda; is the bulk modulus (first Lame-parameter depending on _E_ and _nu_)
  and _J_ denotes the determinant of the deformation gradient.

Value: Any combination of the following sub-context:
- **&lt;stiffness&gt;** - Function describing the Young's modulus
  - Attributes:
    - _type_ - Function type
    - _aging_ - If `true`, a function of time since element activation is specified, otherwise a spatial function is specified
  - Value: Function definition depending on the chosen _type_ and _aging_
- **&lt;poisson&gt;** - Spatial function describing the Poisson's ratio
  - Attribute: _type_ - Function type
  - Value: Function definition depending on the chosen _type_
- **&lt;density&gt;** - Spatial function describing the mass density
  - Attribute: _type_ - Function type
  - Value: Function definition depending on the chosen _type_

See the [expression functions](https://github.com/OPM/IFEM/wiki/Expression-functions) page for the symbolic expression syntax.

### &lt;plastic&gt;

Use this to define a plastic material property.

Attributes:
- _set_ - The topology set to apply the material property to.
- _Emod_ - Youngs modulus
- _nu_ - Poisson's ratio
- _rho_ - Mass density
- _Hiso_ - Isotropic hardening modulus
- _Hkin_ - Kinematic hardening modulus
- _yield_ - Which yield function to use:
  - 1 : von Mises
  - 2 : Drucker-Prager
  - 3 : Prager-Lode
  - 4 : Johnson-Cook
  - 5 : Isotropic hardening
  - 6 : Voce
- _Y0_ - Initial yield stress
- _Yinf_ - Infinite yield stress
- _beta_ - (only for _yield_ = 1, 4 and 6)
- _istrt_ - Start state (0: Elastic, 1: Last solution)
- _A_ - (only for _yield_ = 4)
- _B_ - (only for _yield_ = 4)
- _n_ - (only for _yield_ = 4)
- _Q1_ - (only for _yield_ = 6)
- _C1_ - (only for _yield_ = 6)
- _Q2_ - (only for _yield_ = 6)
- _C2_ - (only for _yield_ = 6)

Value: The material parameters above can be listed the order shown (not recommended).

Example:
``` xml
  <plastic set="mat1" E="206.9" nu="0.29" Hiso="0.12924" yield="1"
           Y0="0.45" Yinf="0.715" beta="16.93" istrt="1"/>
```
This is equivalent to:
``` xml
  <!--                E     nu   n/a rho Hiso   Hkin yield Y0 Yinf  beta  istrt -->
  <plastic set="mat1">206.9 0.29 0.0 0.0 0.12924 0.0 1.0 0.45 0.715 16.93 1.0</plastic>
```
### &lt;contact&gt;

Use this to define contact conditions in the model.

Attribute:
- _formulation_ - Which contact formulation to use (`penalty` or `augmented lagrange`)

Value: One of the following sub-contexts can be specified:
- **&lt;sphere&gt;** - Defines a spherical rigid contact body
  - Attribute: _R_ - Sphere radius
- **&lt;cylinder&gt;** - Defines a cylindric rigid contact body
  - Attribute: _R_ - Cylinder radius
- **&lt;plane&gt;** - Defines a planar rigid contact body

Each of the three sub-contexts above can have the following sub-sub-contexts:
- **&lt;point&gt;** - Defines the location of the master node of the contact body
  - Attributes: None
  - Value: spatial coordinates of the master node
- **&lt;slave&gt;** - Defines the contact surface/edge on the flexible body
  - Attribute: _set_ - Topology set defining the contact surface (or edge in 2D)
  - Value: None
- **&lt;dirichlet&gt;** - Defines the Dirichlet properties for the rigid contact body
  - Attributes:
    - _comp_ - The components to apply the boundary conditions to (one-indexed, string with 1, 2, 3 or combinations).
    - _type_ - The type of the boundary condition specification (`linear`, `expression`).
  - Value: A constant number, the slope or a function expression, in accordance with the given _type_.
    A blank value gives a homogeneous Dirichlet condition.
- **&lt;eps&gt;** - Defines the penalty parameter
  - Attribute: None
  - Value: The penalty parameter

Example:
``` xml
    <contact formulation="augmented lagrange">
      <cylinder R="10.0">
        <point>10.0 -9.0</point>
        <slave set="lower"/>
        <dirichlet comp="12"/>
        <eps value="10.0"/>
      </cylinder>
    </contact>
```
