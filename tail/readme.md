# SIDESHOW BOB — or: How to teach an AI to build a tailplane
<img width="2142" height="775" alt="grafik" src="https://github.com/user-attachments/assets/2b2cc4c1-5199-4e31-896a-b01c2748471f" />

Well, folks. Bob is finished. Digitally, at least. The aluminium has already been ordered, which has added a certain amount of motivation to actually get this thing right. :D

I've previously mentioned my attempts to get AI to do the heavy lifting in CAD. We've come quite a long way since then: a PlanformCreator2 design has become a native SolidCraft model WITH modelling history, plus a STEP file for Sven. Since I think this might be useful to other people, here's how we got there. Including the things that didn't work. That's the more entertaining part, anyway.

## 1. In the beginning, there was a cucumber (in 2D)

I still do the aerodynamic design myself in Jochen's (JxJo) PlanformCreator2. The point of AI isn't to take the fun out of my hobby. It's to take care of the work between the design and the milling cutter.

Our guinea pig is one half of the GARUDA tailplane: 380 mm semi-span, 120 mm root chord and a JX-Fe airfoil blend (thickened to 8.3% at the root so the JR connector fits vertically). Seventeen airfoil sections, Bézier curves defining the leading and trailing edges, and a zero-thickness trailing edge. A fairly straightforward component, really. Or so you'd think.

![PC2 planform and airfoil stations](images/01_PC2_Geometrie.png)

*Figure 1 — Plan view reconstructed from the PC2 data, showing the airfoil stations and the separate hinge line.*

I export the DXF and the airfoil files from PC2. This is the geometry we want to preserve. The DXF isn't just a collection of lines that need to be traced somehow. It already contains the mathematical curves. I'd quite like the CAD software to use them rather than reinvent them according to its own artistic sensibilities.

## 2. How do you talk to a CAD program?

I'm using [SolidCraft](https://solidcraft.io/) (version 0.59.0 for this experiment) and ChatGPT. SolidCraft has a command-line interface (CLI) that accepts modelling commands in JSON. MCP is another option if your AI can communicate directly with the application. We didn't even need that for this experiment.

I give the AI the DXF, the airfoil files and the interface documentation, then describe what I want: a positive model (plug), the original airfoils and planform curves, native modelling operations, a straight hinge line and a mould rib with draft for a solid-core tailplane. The positions and dimensions of the joiner, anti-rotation pin and JR connector are also part of the brief.

The AI reads the data, transforms the coordinates, writes the modelling commands and gives me the PowerShell commands to execute. I run them and feed the error messages, measurements and screenshots back to the AI. Every major step is saved as a separate `.sc` model. That way, we don't have to go right back to the beginning every time the AI decides that today would be an excellent day to reinterpret the geometry.

![Original airfoil splines and control points](images/02_Profilsplines.png)

*Figure 2 — Selected original airfoil splines and the root airfoil's control points. The leading edge is not a polyline.*

## 3. Dead easy: throw in the airfoils, loft them, done. Hahaha.

The first reasonably promising approach split the airfoils into upper and lower curves and reconstructed them using fewer points. Eventually, the computer announced that we had a closed solid. Excellent! Except that it had developed something resembling a beak at the leading edge. Quite appropriate for GARUDA, given that it's a bird. Aerodynamically, however, I doubt that was what Jochen had in mind when he designed the airfoil.

![Early V2 model with a pointed leading edge](images/03_V2_Nase.png)

*Figure 3 — An early model: the pointed leading edge was clearly visible in CAD.*

So we switched to the original B-splines, complete with their control points and knot vectors. No fresh interpolation of the airfoil sections. The leading edge improved, but the next problem was the tip. The dramatic taper and the planform curves running almost perpendicular to the spanwise direction don't exactly make life easy for the CAD kernel.

We built the upper and lower surfaces as a curve network, with a separate tip section. Several lofts timed out, surfaces refused to join, or small gaps remained. After a few more attempts, the skin was finally watertight. Unfortunately, watertight is not the same as smooth.

![V3.5 zebra analysis](images/04_V35_Zebra.png)

*Figure 4 — V3.5: zebra analysis showing irregularities around the separately modelled tip.*

The numerical surface-continuity analysis revealed a kink of more than 12° between the upper and lower surfaces at the tip. The transition to the main section was off by about 1°. The AI had eliminated the gap, but the tangents didn't match. You might never notice this in a nicely lit CAD model. It turns out the zebra isn't just a pretty animal with stripes. It's actually quite useful.

## 4. V4: Let's just do less

The solution was to stop splitting the airfoils at the leading edge altogether. The original, complete cubic B-splines run from the trailing edge around the nose and back to the trailing edge. Put all 17 into one continuous surface loft, using the leading- and trailing-edge Bézier curves as guides. No separately modelled tip anymore.

The attempt without guide curves failed too, by the way. The kernel complained that the control net doubled back on itself, potentially creating a self-intersecting surface. With the guide curves, it finally worked.

![V4 guided loft with zebra stripes](images/05_V4_Zebra.png)

*Figure 5 — V4: continuous guided loft with the airfoil sketches hidden and fewer zebra stripes.*

Now that actually looks like a tailplane. The kernel did, however, take the liberty of creating a tiny strip along the trailing edge as a separate face. It's just a surface seam, not a kink and certainly not a second trailing edge. It can stay. I'm building a glider, not entering a beauty contest for CAD topology.

## 5. Trust is good. Checking the numbers is cheaper than another block of aluminium.

Now I wanted to know whether this thing still had the airfoils I'd designed in PC2. We can extract the mathematical surfaces and compare sections at the original 17 spanwise positions against the reference airfoils. We also examined the leading-edge radii, symmetry and planform curves.

The main surface had 118,363 control points. That's a few too many for the CLI's current control-net export limit of 65,536. So I exported a STEP file and had the AI analyse the B-spline surfaces contained in it numerically. Not an STL or some display triangulation, but the actual CAD surfaces.

The results of our numerical sampling: at the 17 original stations, the airfoil contours are virtually identical; the root leading-edge radius is approximately 0.409 mm. The largest measured spatial deviation from the original planform curves is around 0.024 mm, concentrated at the very outer tip. I can live with that. Between the stations, of course, there is no independently defined PC2 reference surface to compare every square micrometre against.

The root and tip were then capped, and the caps stitched to the outer skin. The result was a closed solid with a volume of approximately 189.67 cm³. STEP is for verification and data exchange; the actual design remains in the native `.sc` model. That's exactly what I wanted.

## 6. Unfortunately, a tailplane is more than just an aerodynamic shape

For solid-core construction, the lower mould needs a rib along the hinge line. In the positive model, this translates into a groove opening towards the lower surface. A 5° draft angle on each longitudinal wall, a width of 0.5 mm at the bottom of the groove and a remaining clearance of 0.15 mm to the opposite airfoil surface (in the Z direction). On a thin tailplane, guessing the height of that rib is probably not a particularly brilliant idea.

![Hinge-line groove and cutting tool cross-section](images/06_Stegnut.png)

*Figure 6 — Root cross-section and a detail of the Boolean cutting tool, drawn from the actual design data.*

So the AI calculated the tool sections from the actual V4 surface. SolidCraft lofted 32 sections into a cutting solid, which was then subtracted from the positive model. This time it actually worked on the first attempt. I was almost a little disappointed.

![V4.1 detail with groove and trailing-edge seam](images/07_V41_Detail.png)

*Figure 7 — V4.1: detail of the finished positive model with the hinge-line groove and the geometrically harmless trailing-edge surface seam highlighted.*

In the final numerical checks, the sampled remaining thickness ranged from 0.1499 to 0.1503 mm. These are CAD calculation results and of course NOT a statement about the accuracy of the eventual machining. The original aerodynamic skin remained unchanged outside the groove. That completes the aerodynamic positive model. The fitting locations are currently represented by sketches; the outer end wall of the rib does not yet have additional draft. Those are details to discuss with Sven, not reasons to start a new aerodynamic design.

## 7. So how can you do this yourself?

My advice is specifically NOT to download a rigid GARUDA script, change the wingspan to 3 m somewhere in the code and hope a machinable wing comes out the other end. Every design is different. The CAD interface is evolving as well. What's genuinely interesting about using AI is having something that can adapt the modelling commands, analyse error messages and verify the results numerically. Provided you give it the right brief and don't just let it do whatever it wants.

A possible starting prompt might be:

> Read my PC2 DXF and airfoil files. Create a native, traceable positive model in SolidCraft. Use the original B-splines and Bézier planform curves without unnecessary re-approximation. Work in individually verifiable steps, save intermediate models, and check airfoil fidelity, surface continuity and solid closure. If something fails, analyse the error before increasing tolerances or changing the intended geometry.

This isn't a magic spell. You WILL get error messages. Every now and then, the AI will explain very convincingly why everything worked beautifully while you're staring at a black hole, a banana, or a CAD kernel that has been contemplating the meaning of its existence for the past ten minutes. You feed it the actual results and carry on.

You don't have to be a programmer. But you do need to know what you want to build and recognise when the result isn't right. That's not terribly different from ordinary model building, is it?

The PC2 project and airfoil data are already on GitHub. The generated modelling commands, CAD data, prompts and documented workflow will be published there as well:

- [GARUDA project](https://github.com/ExploratoryHero/GARUDA)
- [PlanformCreator2](https://github.com/jxjo/PlanformCreator2)

I hope this encourages more people to have a go at designing their own models and moulds. Not every RC glider pilot should have to become a CAD specialist just to get their very own cucumber airborne once in their lifetime. And if this also produces a generally useful workflow for PC2 and SolidCraft, all the better.

Next boss fight: the GARUDA wing. Let's see what Bob makes of that. The AI won't be paying for the aluminium, that's for sure. ;)

peace  
Erik
