One of my weaknesses so far has admittedly been CAD (not designing buildings, but designing wing moulds with envelope curves, airfoil sections and all that stuff).

And what do we have today that we didn't have back then? That's right: AI!

So Erik is going to try doing something with AI... after all, what else am I paying for a ChatGPT subscription for?

My discovery of the year: Solidcraft. Much like SolidWorks/Fusion/FreeCAD, but free and open source. The AI directly generates a STEP file, which I can then import into Solidcraft. I haven't yet found a way to export the modelling steps as well, but hey: better than nothing. I don't want to do the modelling myself... that's what the AI is supposed to do. And it can remember things (when it's not hallucinating, that is). So a certain amount of caution is still required.

The workflow looks like this:
1. Design the wing in PlanformCreator2 as you see fit (AI isn't particularly helpful at this stage).
2. Export the design (DXF).
3. Feed the prompt to the AI and collect the finished model in Solidcraft.
Sounds simple. And it actually is... pretty relaxing and at least as exciting as GTA VI (if not better, but definitely not cheaper).

The beauty of it is that the PC2 data already contains everything needed to define the wing geometry (wing planform, envelope curves and airfoils). All you need to add is the positioning of the dummies, alignment pins, material thicknesses, positive or negative tooling, etc., in the form of a functional specification.

After numerous iterations, I've now reached a point where I'm seriously considering a first milling trial (at least for the tailplane tooling). Once you've fully taught the AI your priorities over a series of iterations, subsequent generation runs become quite fast. You can even swap out the underlying geometry data while keeping the same prompt.

<img width="1289" height="406" alt="grafik" src="https://github.com/user-attachments/assets/92f4c242-03fe-49bb-b057-60ae3d2435c8" />
The PC2 input data. Essentially nothing more than what I've always sent to my mould-making wizard. My airfoil has been thickened to 8.3% at the root so that a JR servo connector fits vertically into the root section. :)

<img width="1222" height="527" alt="grafik" src="https://github.com/user-attachments/assets/0fc3fdae-402c-4817-9ad3-99fe099596b9" />
<img width="1215" height="527" alt="grafik" src="https://github.com/user-attachments/assets/440fa6a9-beb1-405f-a2da-103b7f2fda3e" />
Fully AI-generated tailplane master plug.

<img width="1319" height="788" alt="grafik" src="https://github.com/user-attachments/assets/f4ca06b4-3203-4859-b524-56d4f6ab996c" />


The curvature analysis no longer reveals any significant irregularities either.

Technically, I already have suitable tailplanes... but you start small before tackling the big and expensive thing.

The CAD files for the master plugs and the AI prompts will eventually be available on GitHub.
