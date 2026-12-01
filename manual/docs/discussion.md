# Discussion and Explanation

This page explains the ideas behind LaserCAD: how the objects are structured,
how the ray tracing and the matrix optics work, and why things are done the way
they are. It does not list every class and argument; for that see the generated
[reference](../reference/README.md). For first steps see the
[tutorials](../TutorialLaserCAD.md), for installation and conventions the
[main README](../../README.md).

## Why LaserCAD?

As described in He's reports (see [Report_He_1.pdf](Report_He_1.pdf)) and the
accompanying presentation, it pays off to visualise an optical setup completely
in 3D on the computer in advance. Planning, discussions with colleagues and the
compromises in the lab caused by lack of space and clipping become much easier,
because these problems almost always appear when a pencil sketch is turned into
a real setup. This is especially true for laser systems, where nested beam paths
with many folds are common and every aperture is used sparingly.

Most optics software packages (Zemax and others) offer very precise ray tracing,
which is usually not needed for paraxial laser beams, and in return demand large
amounts of information through an inflexible, non-modular interface. Licences
are expensive, and mechanical parts such as mirror holders, Pockels cell
housings and posts, which are usually the objects that cause the problems in the
lab, can rarely be included.

The goal of LaserCAD is therefore an easy-to-use, script-based, modular program
that turns a setup into a realistic 3D model with a few lines of code, with the
option of manual post-processing and export in FreeCAD. The principles are:

1. Make the typical case simple.
2. Everything can be set in the script, but the defaults are good enough that
   you rarely have to.
3. The code is easy to follow, so that you know where to change something if
   necessary.

## Workflow

A setup is written as a Python script in an IDE (e.g. Spyder), tested there
without FreeCAD (every object can print itself as text) and finally executed in
FreeCAD, which draws the 3D model.

<img src="images/overview_windows.png" alt="IDE and FreeCAD side by side" title="" />

FreeCAD brings its own Python interpreter with its own package paths, so
LaserCAD has to be made importable on both sides. How to do this is described in
the section *Installation* of the [main README](../../README.md) and in the
tutorial `1_ImportTest.py`.

Whether a script runs inside FreeCAD is detected once at import time (the
variable `freecad_da`). All drawing functions use it: outside FreeCAD they print
a text description, inside FreeCAD they create the 3D objects.

## Object structure

All objects of the optical model live in the package `basic_optics` (it contains
more than optics, strictly speaking). The FreeCAD drawing code is kept
separately in `freecad_models`, ready-made assemblies are in `moduls` and
components that do not change the rays are in `non_interactings`. The most
important inheritance relations are:

```
Geom_Object                 position and orientation, drawing
├── Ray                     one-dimensional ray
│   └── Gaussian_Beam       Gaussian beam (q parameter)
├── Beam                    bundle of rays (cone, square, circular, rainbow)
├── Component               aperture, thickness and a mount
│   ├── Opt_Element         changes rays: matrix(), next_ray(), next_beam()
│   │   ├── Lens, Cylindrical_Lens, Thicklens
│   │   ├── Mirror ── Curved_Mirror ── Cylindrical_Mirror, ...
│   │   ├── Grating, Refractive_plane, beam splitters, ...
│   └── non-interacting components (Lambda_Plate, Pockels_Cell, Camera, ...)
├── Composition             elements on an optical axis
│   └── LinearResonator ── CircularResonator
└── Unit_Mount, Post, Composed_Mount   optomechanics
```

### Geom_Object: position, orientation and drawing

`Geom_Object` stores the position `pos` and the inner coordinate system `_axes`,
a rotation matrix whose first column is the `normal` (the direction the object
faces, for a ray the direction of propagation). Setting `pos` or `normal`
updates the axes and calls the hooks `_pos_changed` and `_axes_changed`.
Container objects such as `Beam`, `Composition` and `Composed_Mount` use these
hooks to move and turn their sub-objects along. `get_geom()` and `set_geom()`
read and write position and axes together.

Every object is created at the default position `(0, 0, 80)` with the default
direction `(1, 0, 0)`; positioning happens afterwards. That is why `pos` and
`normal` are deliberately not accepted in a constructor: a composite object can
only be moved correctly once all its sub-objects exist. Passing them, or any
other unknown keyword, produces a warning instead of failing silently.

Drawing follows the same pattern for all objects. `draw()` calls `draw_text()`
outside FreeCAD and `draw_freecad()` inside. `draw_freecad()` first refreshes
the `draw_dict` with `update_draw_dict()` and then calls the object's
`freecad_model` (a function from `freecad_models`) with the entries of the
`draw_dict` as keyword arguments. The `draw_dict` holds everything the drawing
needs, e.g. for a lens radii, thickness, aperture and the geom. All model
functions have defaults for every argument and accept additional keywords, so
the `draw_dict` can be extended freely, for example with
`color = (R/255, G/255, B/255)`. See tutorial `2_PositionAndAxes.py`.

## Rays and beams

`Ray` is a one-dimensional ray with a `wavelength` (in mm; used by gratings and
for colours) and a `length`, from which `endpoint()` follows.
`intersection(element)` returns the intersection with the plane through the
element's `pos` perpendicular to its `normal` and by default sets the ray length
to that point. `h_alpha_to(element)` returns the height and angle of the ray with
respect to an element, i.e. the quantities of matrix optics.

`Beam` is a bundle of rays. The standard model is the cone beam defined by
`radius` and `angle`: the inner ray on the axis determines position, direction
and length, the other rays lie on the cone. Subclasses provide other
distributions (`SquareBeam`, `CircularRayBeam`, `RainbowBeam` with rays of
different wavelengths). The beam is drawn either as a semi-transparent cone
(`draw_dict["model"] = "cone"`) or as a group of single rays.

`Gaussian_Beam` inherits from `Ray` and is described by the complex beam
parameter q, calculated from radius, divergence angle and wavelength. Waist,
radius and divergence are derived from q. It is drawn as the hyperbolic beam
envelope, which looks nice but takes longer in FreeCAD than a cone.

All beam types are shown in tutorial `3_RaysAndBeams.py`.

<img src="images/rays_and_beams.png" alt="some nice beams" title="" />

## Components and optical elements

`Component` adds what every physical part has: `aperture`, `thickness` and a
`Mount`. When the component is moved, its mount moves along. Components that do
not change the rays (wave plates, Pockels cells, cameras, ...) are collected in
`non_interactings`, see below.

`Opt_Element` is the base class of everything that changes rays. It defines

- `matrix(inray)`: the 2x2 ABCD matrix (default: unit matrix),
- `kostenbauder(inray)`: the 4x4 Kostenbauder matrix (ABCD matrix plus
  dispersion; for non-dispersive elements the rest is the identity),
- `next_ray(ray)`: the outgoing ray,
- `next_beam(beam)`: applies `next_ray` to every ray of the beam, or
  `next_gauss` for a Gaussian beam.

### How a ray passes an element

There are three ways an element computes the outgoing ray:

- **Pass through** (`just_pass_through`, the default): the ray is moved to the
  intersection point, its direction is unchanged.
- **Paraxial refraction with the ABCD matrix** (`ABCD_refraction`, used by thin
  lenses): the ray direction is split into a component along the element normal,
  a meridional component in the plane through the intersection point and the
  element centre, and a sagittal component perpendicular to both. Height and
  angle in the meridional plane are transformed with the matrix, the sagittal
  component is kept. This extends matrix optics to three dimensions.
- **Exact vector optics**: mirrors use the vector law of reflection
  a2 = a1 − 2 (a1·N) N, curved surfaces first intersect the ray with the sphere
  (or cylinder, paraboloid) and use the local normal, refracting surfaces use
  the vector form of Snell's law.

<img src="images/reflection_formular.png" alt="law of reflection" title="" />

Here a1 and a2 are the directions of the incoming and outgoing ray and N is the
normal of the mirror (Springer Handbook of Lasers and Optics, p. 64 ff).

Gaussian beams are transformed with the ABCD law (Kogelnik):

<img src="images/ABDC_q.png" alt="ABCD law" title="" />

where q1 and q2 are the beam parameters of the incoming and outgoing beam.

### Ray tracing and matrices

LaserCAD computes two things that are related but not identical:

- The **ray tracing** (`next_ray`, `compute_beams`) determines where the rays
  actually go. For mirrors, curved mirrors, thick lenses and refracting surfaces
  it is exact, so tilted curved mirrors show astigmatism and aberrations.
- The **matrices** (`matrix()`, `Composition.matrix()`) describe the paraxial
  behaviour and are used for Gaussian beams and resonator eigenmodes.

`matrix()` takes the incoming ray as argument, so an element can return a matrix
that depends on the angle of incidence. A grating always does this (its
magnification depends on the incidence and diffraction angle). For curved
mirrors there is a switch: by default `Curved_Mirror` returns the matrix for
normal incidence (C = −2/R) independent of the angle. If the class attribute
`angle_dependent_matrix` is set to `True`, the tangential and sagittal powers
2/(R cos θ) and 2 cos θ/R at the actual angle of incidence θ are used (for the
horizontal beam coordinate; exact for horizontal or vertical planes of
incidence):

```python
Curved_Mirror.angle_dependent_matrix = True   # for all curved mirrors
```

The default is `False`, so existing results do not change.

## Lenses

`Lens` is a thin lens with a `focal_length` in mm (argument `f` in the
constructor). Changing the focal length updates the matrix; the ray is refracted
with `ABCD_refraction`. `Cylindrical_Lens` focuses in one plane only.

`Thicklens` is a real lens with spherical surfaces (biconvex or plano-convex),
refractive index, aperture and edge or centre thickness. The radii follow from
the lens maker's equation. Rays are refracted exactly at both surfaces.
Total internal reflection is not handled here (unlike `Refractive_plane`).

For a thick lens it matters where distances are measured from:

- `pos` of the lens is the **front vertex**. When a `Thicklens` is added to a
  composition, the optical axis continues at the rear vertex, i.e. the
  composition advances by the thickness.
- `matrix()` is the **exact paraxial matrix from the front vertex to the rear
  vertex**: refraction at the first surface, propagation by the thickness inside
  the glass, refraction at the second surface. It has determinant 1,
  C = −1/f, A = 1 + h2/f and D = 1 + h1/f.
- `h1` and `h2` (from `calc_principal_planes()`) are the positions of the
  principal planes relative to the vertices, following
  [Cardinal point (optics)](https://en.wikipedia.org/wiki/Cardinal_point_(optics)).
  Positive means outside the lens. `h1` is measured from the front vertex
  against the direction of propagation (the sign is flipped on purpose compared
  to the usual convention), `h2` from the rear vertex along the direction of
  propagation.

To image an object at distance g in front of the first principal plane to the
image at distance b behind the second one (1/g + 1/b = 1/f):

```python
comp.propagate(g)
comp.propagate(lens.h1)   # now at the front vertex
comp.add_on_axis(lens)
comp.propagate(lens.h2)   # from the rear vertex to the second principal plane
comp.propagate(b)
```

The matrix of this composition has B = 0 and A = −b/g, as expected for an
imaging system.

## Mirrors

`Mirror` uses the law of reflection. Most of its code deals with the
orientation, given by two angles: `phi` turns the outgoing beam relative to the
incoming one in the xy plane (phi = 180: back reflection, phi = 90: a 45° mirror
that turns a beam from x to y, phi = −90 to −y), `theta` turns it out of the xy
plane. A new mirror is oriented so that a beam along x is deflected by these
angles. The overridden `set_geom` turns the mirror so that a beam with the given
geom is deflected by phi and theta; after `set_geom(geom)` the mirror therefore
usually does not have the orientation of `geom`. The mirror can also be oriented
directly via its `normal` (then phi and theta lose their meaning) or with
`set_normal_with_2_points`.

The normal of a mirror usually points in the direction of the incoming beam,
not against it: a default ray and a default mirror both point along x, and the
ray is reflected back. For an infinitely thin mirror this makes no difference.

`Curved_Mirror` is spherical with a `radius` (positive = concave, focal length
radius/2). The ray is intersected exactly with the sphere and reflected at the
local normal (Springer Handbook of Lasers and Optics, p. 66). If a ray misses
the sphere completely, a warning is issued and the ray ends in NaN, so the
problem becomes visible instead of producing a wrong beam. The same holds for
`Cylindrical_Mirror`. Further variants are rectangular, stripe and
off-axis-parabolic mirrors (`Off_Axis_Parabola`, exact reflection at the
paraboloid).

Lenses and mirrors are shown in tutorial `4_LensesAndMirrors.py`.

<img src="images/opt_elements.png" alt="lenses and mirrors" title="" />

## Refraction and total internal reflection

`Refractive_plane` is a single plane surface with the relative refractive index
n2/n1. It uses the vector form of Snell's law (Springer Handbook of Lasers and
Optics, p. 68). If the ray cannot leave the denser medium (total internal
reflection), it is reflected at the plane instead of producing an invalid
direction.

Elements made of refracting surfaces inherit this behaviour:
`ThickBeamsplitter` in transmission (refraction at front and back side,
including the lateral beam offset; the side from which the ray comes is taken
into account) and `Transmission_Disk` (a plane-parallel plate under an angle of
incidence, e.g. an extended TFP).

## Gratings

`Grating` simulates a reflection grating with the grating constant `grat_const`
(default 0.005 mm) and the diffraction `order` (default 1). `next_ray` computes
the diffracted ray in vector form; the wavelength of the ray matters, which is
why the light source of setups with gratings should have the right wavelength
(or use a `RainbowBeam`). Width, height and thickness are used for drawing and
for the dedicated `Grating_Mount`.

<img src="images/grating_theory.png" alt="grating theory" title="" />

Tg is a unit vector perpendicular to the grating lines, Tp points along the
lines, ns is the surface normal, ni and nr are the directions of the incident
and diffracted ray, and the k are the corresponding wave vectors. The grating
vector G has the length 2π/d with the line distance d. The incident wave vector
is split into a component parallel to the surface and a normal component; the
m-fold grating vector (m = diffraction order) is added to the parallel
component, and the normal component is chosen so that the diffracted wave
vector has the same magnitude as the incident one. Source:
[COMSOL Ray Optics User's Guide](https://doc.comsol.com/5.5/doc/com.comsol.help.roptics/roptics_ug_optics.6.58.html).

The matrix of the grating depends on the angle of incidence
(A = cos θout / cos θin, D = 1/A), and its Kostenbauder matrix contains the
angular dispersion, so `Composition.Kostenbauder_matrix()` of a setup with
gratings describes its dispersion. The compressor and stretcher modules compute
their GDD and TOD analytically from the diffraction angle.

## Apertures

The `aperture` of a component (its diameter in mm) is used for drawing and to
choose the default mount. It does **not** clip rays: LaserCAD does not check
whether a ray hits an element inside its aperture, and rays outside the aperture
pass as if the element were larger. Only geometric misses are reported, e.g. a
ray that misses the sphere of a curved mirror.

So it is up to the user to check in the 3D model whether the beams fit through
the optics. In the multipass amplifier modules (type I and II) with many round
trips, spots outside the aperture of the large mirror are currently accepted on
purpose.

## Compositions

`Composition` is the container for an optical setup. It keeps track of the
optical axis, places and names the elements, computes the beams and the overall
matrix and draws everything together.

- `propagate(x)` moves the end of the optical axis by x mm.
- `add_on_axis(element)` places an element at the end of the optical axis and
  aligns it; the axis continues behind the element (after reflection,
  refraction, diffraction, ...).
- `add_fixed_elm(element)` inserts an element without moving it; it is still
  part of the beam path.
- `add_supcomposition_on_axis` and `add_supcomposition_fixed` insert the
  elements of a smaller composition (e.g. a module) in the same way.
- The light source (`set_light_source`) is the starting beam. Its inner ray is
  the start of the optical axis, so it must have the right wavelength in setups
  with gratings; `redefine_optical_axis` changes the axis afterwards.
- The **sequence** is the list of element indices in the order the light passes
  them. Repeated indices describe multipass setups (`set_sequence`).
- `compute_beams()` propagates the light source through the sequence,
  `matrix()` multiplies propagations and element matrices along the optical
  axis (each element gets the actual incoming ray, see above), and
  `Kostenbauder_matrix()` determines the Kostenbauder matrix numerically by
  tracing slightly displaced, tilted and detuned rays.
- When the composition is moved or turned, all elements, the optical axis and
  the beams move along.
- `draw()` draws elements, beams and mounts.

The intended workflow is to build a composition for each part of the planned
setup, fill it with `propagate` and `add_on_axis`, and combine the parts. Good
examples are the modules in `moduls` (telescope, white cell, amplifiers,
stretcher, compressor) and tutorial `5_Composition.py`.

<img src="images/composition.png" alt="composition" title="" />

For setups where a beam splitter creates a second beam line,
`Multi_Beamline_Composition` manages several beam lines (see the interferometer
module). `export_to_TikZ` writes a 2D sketch of a composition as TikZ code for
LaTeX documents.

## Resonators

`LinearResonator` inherits from `Composition` and describes laser resonators and
regenerative amplifiers. Elements are added as usual; the first and last element
are the end mirrors. `compute_eigenmode()` calculates the eigenmode as a
Gaussian beam from the round-trip matrix (using the wavelength of the
resonator), and `compute_beams()` draws it. The output coupler is set with
`add_output_coupler` or `set_output_coupler_index`; for regenerative amplifiers
`set_input_coupler_index` turns the resonator so that the beam at the input
coupler starts at the default position and direction, which makes it easy to
attach the beam line of the seed. `CircularResonator` does the same for ring resonators.

See tutorial `6_LinearResonator.py`.

<img src="images/resonator.png" alt="resonator" title="" />

## Mounts

One of the strengths of LaserCAD is the automatic insertion and positioning of
optomechanics. The code is in `mount.py`; the idea is as follows.

### Unit_Mount

The smallest unit is the `Unit_Mount`, a `Geom_Object` with two essential
properties: the `model` (e.g. `"POLARIS-K1"`), which names an STL file with the
3D shape, and a `docking_obj`, another `Geom_Object` that marks the point where
the next part is attached (e.g. the M4 thread of a 1 inch mirror mount). A
`Unit_Mount` thus relates two points in space. The default model
`"dont_draw"` has no STL file, is not drawn and docks at its own position.

The available models are the STL files in `freecad_models/mount_meshes/`
(subfolders `mirror`, `lens` and `special_mount`). Each folder has a CSV table
(e.g. `mirrormounts.csv`) with name, aperture, docking position and normal and
colour of every mount; `set_by_table` reads these values when the model is
found. The STL files are aligned so that the mount holds an element located at
(0, 0, 0) with normal (1, 0, 0).

With `is_horizontal = True` (the default) the mount stays upright: its z axis is
always (0, 0, 1) and its normal only turns in the xy plane. Most mirrors in a
setup deviate little from the table plane, and optomechanics generally bring an
arbitrary normal step by step back to directions parallel or perpendicular to
the table, so this approximation fits well. `reverse` and `flip` turn a mount
around, e.g. to hold a mirror from the other side.

### Post

`Post` works like a `Unit_Mount`, with two differences. Its axes are fixed
(`axis_fixed = True`), so a post always stands vertically. And it has a lower
limit (`set_lower_limit`, default 0 = table surface): the post always reaches
from its docking point down to this limit, and a suitable 1 inch post is chosen
for the height (`find_1inch_post`). The remaining difference is filled with a
spacer that can be exported from FreeCAD for 3D printing. If, for example, a
group of elements stands on a 20 mm plate, setting the lower limit of their
posts to 20 makes the posts end on the plate.

### Composed_Mount

The default mount of a component is a `Composed_Mount`, a chain of mounts in
which each part is attached at the docking point of the previous one (`add`),
typically a mirror or lens mount followed by a post. It can be created from a
list of model names, e.g.
`Composed_Mount(unit_model_list=["POLARIS-K1", "1inch_post"])`. Moving or
turning it moves all parts.

When a component is created or its aperture changes, a default mount is chosen
by `get_mount_by_aperture_and_element` from element type and aperture:
lenses get a lens mount on a 0.5 inch post, mirrors a POLARIS or KS mount on a
1 inch post. Other elements get an invisible mount. Lenses larger than 4 inch
have no catalogue mount; they get an invisible mount and a warning. Many
elements define their own `set_mount_to_default` (gratings, rectangular optics,
crystals, ...), and any mount can be replaced with `set_mount`.

## Non-interacting components

Components without `next_ray`, such as `Lambda_Plate`, `Pockels_Cell`,
`Faraday_Isolator`, `Camera` or `Crystal`, are collected in `non_interactings`.
They contain materials with a refractive index different from 1, but their
effect on the beam path is usually small, especially for collimated beams, and
the material data are often not known while planning. LaserCAD therefore
neglects their influence: they are drawn with their mounts but leave the rays
unchanged. Assuming negligible thickness, they are inserted into a composition
like optical elements with `add_on_axis` or `add_fixed_elm`. If the refraction
matters, model it with optical elements such as `Refractive_plane` or
`Transmission_Disk`.

## Literature

- F. Träger (ed.), *Springer Handbook of Lasers and Optics*, Springer, 2012:
  reflection p. 64 ff, intersection with spheres p. 66, refraction p. 68.
- J. P. Taché, *Derivation of ABCD law for Laguerre-Gaussian beams*, Applied
  Optics 26, 1987.
- COMSOL Ray Optics User's Guide, diffraction gratings (link above).
- He, report 1 on LaserCAD: [Report_He_1.pdf](Report_He_1.pdf).
