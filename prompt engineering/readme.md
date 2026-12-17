Build a reusable workflow that converts a PlanformCreator2 (PC2) DXF export into a SolidCraft document (.sc) and a closed STEP solid. Use the DXF as the sole geometry input. The workflow should work with any compatible export without changes to the code.

1. Read the geometry

Extract the leading-edge and trailing-edge guide curves, the airfoil section curves, and their spanwise station positions. Preserve the DXF curve definitions, including spline degree, control points, knots, and weights where present.

Determine units, axis orientation, and the association between each section and its station from the export. If the DXF leaves any of these ambiguous, expose the missing information as an import option and report what the user needs to specify. Keep project names, dimensions, station counts, and layer names out of the geometry logic.

2. Place the sections

Position each section at its specified station. Use the guide curves to establish the local leading edge, trailing edge, and chord. Preserve the section’s camber, thickness, and trailing-edge gap. Check whether each curve is already at its intended scale before applying a transformation.

Retain any section orientation or offset explicitly defined in the DXF. If the export contains only a planar layout, use a common chord plane and document that assumption.

3. Build the surface and solid

Use every supplied section and both guide curves. Establish corresponding points on adjacent sections so that the upper surface, lower surface, leading edge, and trailing edge remain aligned through the loft. For a blunt trailing edge, track its upper and lower endpoints separately.

Interpolate smoothly between stations while preserving the supplied geometry at each station. Document the interpolation method and fitting tolerance. Preserve the nose shape and inspect the transition near the tip, especially where chord or section spacing changes rapidly.

Close the root and tip according to the supplied geometry. Add a trailing-edge face wherever the sections define a finite gap. Sew the faces into one closed solid.

4. Export and verify

Save a SolidCraft document containing the solid, the section curves, and the guide curves. State whether editing a reference curve updates the solid directly or requires rerunning the import. Export the final solid as STEP.

Reopen the STEP file and verify that it contains exactly one valid, closed solid. At every input station, intersect the exported solid with the section plane and compare the resulting contour with the original DXF section. Check both guide curves and the trailing-edge gap along the span. Report the largest measured deviations, their locations, and the sampling method. Assess smoothness between stations separately, since the DXF defines no unique surface there.

Deliver the SolidCraft document, the STEP file, and a short validation report listing the import settings, assumptions, tolerances, and measured results.
