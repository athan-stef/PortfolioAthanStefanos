# Ballute Testing

## Running Summary
This project is to create a scale prototype of a novel parachute design called a Ballute. I have already designed the geometry of the Ballute within my student team, now I set out independently to create an aerodynamically similar prototype suitable for car-tow testing.

As of 04/12/2026 the following has been completed.
- Goals and expectations defined
- Flow field simulation investigated
- Prototype sized for Reynold's similarity
- Fabric porosity investigated
- Final material selected
- New dimensionally stable sewing shapes generated
- Material ammount calculated
- Design revised to improve airflow
- Fabric acquired and cut
- Vent holes hemmed
- Lower gores sewn

For those that are curious, read onward!

*This section will turn into a detailed abstract once the project is complete*
## Brief
During my time at Monash High Powered Rocketry I designed a high alttitude recovery parachute. This is a novel concept called a Ballute. For more details see the [report section](../ballute.md) I wrote on it. 

<img src="ballute_diagram_airflow.png" alt="Ballute Airflow Diagram" height="300">

The parachute was designed for a 100,000 ft (30 km) rocket. A Ballute was selected over a traditional drogue parachute due to the inability to model low density inflation dynamics that could lead to an irrecoverable canopy collapse. The Ballute addresses this problem by using an inflatable design that can inherently not enter an unstable collapsed configuration, using the weight of the rocket to allign vents with the airflow. 

Now that I have graduated others will carry on the final manufacturing and testing of the Ballute. I want to manufacture this parachute at home to test it, purely out of curiosity and passion.

## Goals and Expectations
There are a few things I want to get from manufacturing and testing this parachute.

### Manufacturability 
Clearly this is a strange parachute, and it will be strange to make. It has been made on the hobby level and [professional level](https://www.youtube.com/watch?v=4WhBfoOEUjY) so it is certainly possible. The student team is currently manufacturing one, the steps are clear and feasible. I wish to try and improve upon this process and find downfalls that can be improved through trial and error.

### Behaviour
The Ballute is a device made for high subsonic and supersonic airflow, so its behaviour in lower speed regimes is of great interest. Companies such as [Copenhagen Sub-orbitals](https://copenhagensuborbitals.com/) have done low speed drop tests and the Ballute performed well, inflating and effectively slowing the payloads descent. Doing further drop tests will validate estimates of inflation pressure at certain flight stages as detailed in the [report](../ballute.md). Additionally, physically verifying the Ballute remains positively pressured at low speeds is a great sanity check for the final stage of descent for this parachute before the main parachute deploys.

## Aerodynamic Conversation?
Before manufacturing the Ballute I'd like to write some qualitative discussion on [CFD](ballute%20CFD%20Validation%20Report) that was conducted for this parachute to better understand the flow characteristics around the parachute. While the simulation could be improved, it will still provide valuable insights. 

The parameters for the below simulation are:
* Airspeed 140 $m\ s^{-1}$
* Air Density 0.17 $kg\ m^{-3}$
* Air Dynamic Viscosity  0.00001472 $Pa\ s$ (27 km)
* Reynolds Number 2,368,682 (Ref length 1.456 m) 

<img src="ballute_vel_CFD.png" alt="Ballute Airflow CFD" height="300">

The rigid-body airflow simulation of the Ballute above, conducted at an airspeed of 129 m/s and an altitude of 27 km, indicates an expected stagnation region along the leading edge of the burble fence, followed by extensive flow separation downstream. This separated flow is the primary mechanism contributing to the Ballute’s aerodynamic drag. The resulting pressure distribution may also influence the Ballute’s structural deformation, causing the forward surface to flex inward while the aft region bulges outward in response to the lower pressures along the sides.

Comparing this to the potential flow around a cylinder (Due to high Re) the similarities are clear. With stagnation regions fore and aft of the parachute and accelerating flow over the burble fence. 

<img src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTqFnKEyuZHl429ivRcRD5EvWMEQvko3Y0rIXkGOGuapmUb4xLW3Ut3zwt1&s=10" alt="Description of image" height="300">

However the more complex wake characteristics apparent in the CFD simulation are not present for standard cylinder flow. Perhaps looking at a triangular bluff body will reveal the mechanism behind these formations. From a [CFD study on flow fields around equilateral triangles](https://www.tandfonline.com/doi/full/10.1080/19942060.2020.1721332#d1e2168) some further insight can be gained. 

<img src="triangle_CFD.jpg" alt="Triangle Bluff Body CFD" height="400">

We can see here the flow has a significant free shear layer similar to the Ballute where the detached boundary layer from the burble fence creates a harsh gradient between the wake and the free stream. At this point it is wise to mention there is definitely necking in this simulation. The boundaries of the simulation domain are clearly not large enough, the constriction of the flow between the Ballute and the spanwise domain walls are causing artificial acceleration of the flow which may alter pressure and velocity fields.

The flow fields detailed above will be of valuable qualitative insight when testing begins. The comparison to literature confirm the validity of the flow structures seen in the Ballute simulation. 

## Geometry Sizing
The rocket has a designed diameter of 1.465 metres for its intended rocket. Creating a smaller test article is less expensive and easier to test. Implementing Reynolds similarity will match the inertia dominated flow of the Ballute in its design case.

Upon initial iterations not documented here, it seems the parachute needs to be quite large to match the Reynolds number without requiring a ridiculous airspeed. Drop testing will not be feasible as the airspeed requirements are too large. As a matter of fact, I am legally bound to 100 km/h on Victorian roads so unless I find a private runway, I am also restricted by testing speeds. It would have been nice to control the diameter over the airspeed but it appears for this high Reynolds number, the road laws will be the limiting factor.

$$
L = \frac{Re \mu}{\rho V} = 1.158 m
$$

That diameter is a little larger than I'd like which is unfortunate, but it will make some other sewing problems more manageable down the line, there's always a good view at the end of the world! This test parachute will be 79% the size of the original. Now that the preliminary maths is complete. It is time for material selection!

## Material Selection
For the original design, the selected material is [70 GSM ripstop polyester](https://www.extremtextil.de/en/polyester-pu-coated-70g-sqm/70278.WEI) with a polyurethane coating. What the polyester lacks in tensile strength compared to nylon it makes up for in its UV resistance, low temperature resilience and hydrophilic nature which is an important factor for high altitude flight. 

For my test article I am going to make the parachute from ripstop nylon for it is more available. I wonder what bearing the fabric's porosity has on the function of the Ballute?

### Fabric Porosity

**This next section is what I'd call an indulgence of a curiosity, which cummulated in some weak results that gave me a little insight. I'd recommend scrolling on past to the final material [selection](#final-material-selection)**

Another design consideration is the porosity of the fabric. The aforementioned Polyester is PU coated which gives the fabric an effective porosity of zero. This allows the design to act like a balloon and only lose air through seams and vents. Is it truly necessary to have a non-porous fabric? Would the Ballute remain inflated with a lower rigidity? Upon initial consideration as long as the mass of air lost through the fabric is balanced by air through the inlets the Ballute should stay inflated. To approximate mass flow through the fabric I will use the Darcy-Forchheimer equation for porous media. The [Darcy-Forchheimer equation](https://www.simscale.com/knowledge-base/predict-darcy-and-forchheimer-coefficients-for-perforated-plates-using-analytical-approach/) can be seen below

$$
-\Delta P = \mu d L u_D + \frac{\rho}{2} f L u_D^2
$$
- p: pressure drop
- $$\mu$$: fluid viscosity
- d: Darcy linear viscous coefficient
- L: fabric thickness
- $$u_D = Q/A$$: Darcy velocity
- $$\rho$$: fluid density
- f: Forchheimer coefficient

For this highly turbulent flow the viscous linear term can be neglected. The Forchheimer coefficient is given by 

$$
f=\frac{k}{L}
$$

Where k is the pressure resistance factor which can be given by

$$
k = [0.707*(1-\phi)^{0.375}+1-\phi ^2]*\frac{1}{\phi^2}
$$

$$\phi$$ is the fabric porosity which is the pore to total area ratio. For non circular holes the hydraulic diameter can be given by

$$
d_h = \frac{4 \times open\ volume}{wet\ surface\ area}
$$

This follows Idelchik's method which is available for $0 < \frac{L}{d_h} < 0.015$ and $Re > 10^5$

I now need to estimate the porosity of the fabric, I will assume the tiny gaps between the weaves of fabric are similar to the apertures in the Darcy-Forchheimer setup.

Here is a photo of some 70 GSM ripstop nylon I have lying around compared to my slightly wounded thumb. Clearly the 'pores' are at a scale where I need a microscope to confidently measure them.

<img src="nylon_por_ex.jpg" alt="Nylon Porosity Example" height="300">

But, if I assume the fabric is entirely made of nylon with no pores then I can find the weight it should be, hence the weight that the pores remove! Like a missile or something. The fabric weighs 30 grams on my kitchen scale, which arguably is lacking some precision, whatever. The fabric is 1.01 x 0.45 x 0.00014 m and weighs 30 grams. Nylon 66 is about 1.14 $g/cm^3$, so with a volume of 63.63 $cm^3$ the fabric should actually weigh 72.5 g. This approach is valid because the specific nylon I am testing is not treated or calendered, hence the porosity estimation method here is reasonable.

This means we can equate our weight fraction to our void fraction assuming the fibres don't have an egregious amount of space inside them for some reason (they don't).

$$
\phi = \frac{V_{Void}}{V_{Total}} = 1 - \frac{m_{fabric}}{m_{solid}} = 0.586\ or\ 58.6 \\%
$$

This value is right in the range I am expecting, nice! Maybe you aren't so bad after all steely kitchen scale.

Now to find the Forchheimer coefficient we have

$$
k = [0.707*(1-\phi)^{0.375}+1-\phi ^2]*\frac{1}{\phi^2} = 3.391
$$

$$
f = \frac{k}{L} = \frac{3.391}{00.00014} = 24222.8\ m^{-1}
$$

The Idelchik approach assumes that Darcy's coefficient is zero and given I expect the flow to be highly turbulent, assuming an inertially driven flow is not unreasonable.

Now we need to calculate the expected pressure inside the Ballute to derive our pressure difference that will drive the airflow through the walls of the Ballute. The test flow regime will be at 100 km/h at approximately 100 m ASL. We can do this by finding the isentropic stagnation pressure inside the Ballute, which assumes air enters through the inlets and stagnates.

$$
P_0 = P * (1 + \frac{\gamma - 1}{2}M^2)^{\frac{\gamma}{\gamma - 1}}
$$

Where $\gamma = 1.4$ and $M = 0.082$, we have a stagnation pressure of 100598 Pa, which is only a 469 Pa increase from the atmospheric pressure! Now we can use this to find a Darcy Velocity from the Forchheimer equation.

$$
u_d = \sqrt{-\frac{2 \Delta P}{\rho f L}} = \sqrt{-\frac{(2)(-469)}{(1.213)(24222.8)(0.00014)}} = 15.1 m/s 
$$

Hence, with a 79% scale Ballute of surface area 4.577 $m^2$ our volumetric flowrate is $Q = u_D * A = 69.1 m^3/s$. Wow, that is a lot of air, which equates to 83 kg/s.

Now to calculate the mass flowrate into the Ballute from the airstream. We have total pressure, we just need total temperature which is given by

$$
T_T = T*(1+ \frac{\gamma -1}{2}M^2) = 293.542\ K\ or\ 20.392\ C ^\circ \ @\ 20\ C ^\circ \ ambient
$$

Using the compressible mass flow equation with a discharge coefficient of 0.5 and a total inlet area of 706.481 $cm^2$

$$
\dot{m} = \frac{Ap_T}{\sqrt{T_t}} \sqrt{\frac{\gamma}{R}}  M(1 + \frac{\gamma - 1}{2} M^2)^{-\frac{\gamma + 1}{2(\gamma - 1)}} \frac{1}{C_D} = 1.184 kg/s
$$

Hmmm, this is a reasonable result, however it is a far cry from the supposedly exiting 83 kg/s of air. This disparity is quite large and the method of arriving at these results has some key assumptions that make these numbers only useful as a quantitative indicator.
- A constant Ballute internal pressure is assumed
- airflow through the fabric is assumed to be homogenous
- the Forchheimer equation is designed for constant apertures that won't fully encapsulate nylon fabric
- The inlet pressures and airspeeds are assumed to be ideal.

This is far too simple of an analysis to get reliable results but I believe it served its purpose of determining that the Ballute fabric must be impermeable to function properly. 

### Final Material Selection
Given the above findings, I will need to find a coated nylon fabric or something to serve the same purpose. It needs to completely block air and be strong enough to withstand aerodynamic forces at 100 km/h. Using my knowledge of my previous design, the flagging force is going to be the highest force the fabric sees. Which is the flapping of the fabric in the airstream before it inflates. The ARCAS engineers, who I strive to be as epic as one day, estimated the flagging force to be given by $F_{flag} = 2qR$. So for the test case on the highway the expected flagging force can be easily calculated to be

$$
q = \frac12 \rho V^2 = 467.737\ Pa
$$

$$
F_{flag} = 2qR = 541.64\ Nm^{-1}
$$

So now we have our required strength. This number equates to roughly 60 kg of force per metre of fabric, air is tough! 

These are two 70 GSM ripstop nylon fabrics that have a polyurethane coating and are cheap! 

[fabric 1](https://www.profabrics.co.uk/products/clearance-proofed-ripstop-nylon?variant=40114973507673)

[fabric 2](https://www.profabrics.co.uk/products/silicone-coated-ripstop?variant=53518531461501&country=AE&currency=GBP&utm_medium=product_sync&utm_source=google&utm_content=sag_organic&utm_campaign=sag_organic)

As for verifying their strength, for this loading the factor of safety is already quite high. [Similar fabrics](https://www.paskal.com.au/70-denier-nylon.html) with technical datasheets rate breaking strength in the weft direction at 402 N following AS2001.2.3.1. This testing standard, which I've had the pleasure of reading, uses the strip method on a 50 mm sample. This means the breaking strength per metre would sit at approximately 8 kN in the fabrics weakest direction. Something tells me if this Ballute sees 8 kN/m during testing, I'll be seeing pearly gates, so these fabrics will suffice.

### Material Amount
Now to figure out how much fabric I'll need per ballute. For reference, here are the sewing templates for your curious eyes (who am i even talking to?). These are both the variants for the vented gores, to get the shape for non vented gores requires removal of the vent shroud for the top gore, and to simply not cut out the vent for the lower gore. Really complicated stuff huh, so this will be done manually on paper.

[Upper Gore Template](ballute_IV_lower.pdf) - 
[Lower Gore Template](ballute_IV_upper.pdf)

*PS. These sewing templates were quite precarious! The original templates where made from flattening the curved gore within the CAD model. However, due to SolidWorks energy minimisation method for flattening doubly-curved surfaces, the sewing shapes warped enough to cause dimensional mismatch between components. I did not forsee this and have learnt from my mistakes. To circumnavigate the distortion from flattening which could not be tamed, I have made a dodecahedral version of the Ballute, and scaled it to match the loss in arc length from a continuous sweep model. This comparison and an expression for the scaling factor given arc sweep angle can be seen below.*

<img src="dodec_compare.png" alt="Dodecahedron approximation comparison" height="300">

$$
\frac{L_{arc}}{L_L} = \frac{\theta}{2sin(\theta/2)}
$$

Each component (bar a circular cap) has 79% scale box dimensions as listed in cm:
- Upper Gore 72 x 30
- Lower Gore 96 x 35
- Vent Shroud 13 x 29

For one Ballute there are 12 gores, so
- 12 x Upper Gores
- 6 x Lower Gores
- 6 x Vented Lower Gores
- 6 x Vent Shroud's
- 1 x End Cap

The target roll of fabric is 150 cm in width, hence the shapes will be laid out as such relative to roll length at a width of 150 cm

|Segment Items|Consumed Roll Length (cm)|
|-----|--------------------|
|4 x lower gores|96|
|2 x lower gores + 2 x vented lower gores|96|
|4 x vented lower gores|96|
|5 x upper gores|72|
|5 x upper gores|72|
|2 x upper gores + |72|
|6 x vent shroud + 1 x cap|29|

# Design Revision - Airway Improvement

The former design had the lower gore and burble fence as one continuous piece of fabric, with the upper gore being sewn to the lower gore to form the burble fence. Once fully complete, this would isolate the volume inside the burble fence prohibiting its passive inflation. This layout also needed an additional piece of fabric for the vent shroud which increases complexity and created geometry that would cause significant turbulence at the vents.

The below diagram shows the change in fabric arrangement, showing continous pieces as a single colour.

<img src="IV_fabric_diagram.png" alt="Fabric Rearrangement" height="300">

This design change makes the upper gore a continuous fabric piece that transitions into the burble fence which allows for the vent shroud to be integrated. Sewing the upper and lower gores together across the vent openings allows air to flow into the burble fence (blue) and have an uninterrupted path into the ballute along the vent shroud (green) in the image below.

<img src="improved_vent_demo.png" alt="Improved vent design" height="300">


# Manufacturing
This section will document the manufacturing methods used to construct the ballute.

## Seams
All longitudinal seams between gores will be [flat felled seams](https://www.seamwork.com/sewing-tutorials/sewing-flat-felled-seams). All seams where this is not possible will be double straight stitches. Tex 40 - 70 polyester thread is being used for all seams on the parachute.

<img src="manufacturing_imgs/lower_gore_seam.jpg" alt="Flat Felled Seam" height="400">

This seam was selected because it is a 4 layered seam that encases both raw edges, this makes it quite strong. It's not abnormal for these seams to be stronger than the surrounding fabric, which makes them ideal for parachutes. With tex 40 thread this seam is practically indestructible under my own strength, seams are cool!

<img src="manufacturing_imgs/seam_rip.jpg" alt="Seam strength test" height="400">

## Shroud Line Attachment
12 shroud lines need to attach to the parachute for this design. Hollow braided 1.6 mm dyneema line will be used.

### Attachment to the skirt
To attach the shroud lines to the skirt they will be looped through 25 mm polyester webbing stitched onto the seams. The ASTM standard D1683 proposes a formula to estimate the breaking strength of sewn seams for a 301 lockstitch machine. 

$$
F_{seam} = k \times F_{thread} \times \omega \times L
$$

Where $F_{seam}$ is seam strength per 10 mm, $k$ is the 301 lockstitch factor of 1.5, $F_{thread}$ is the thread breaking strength, $\omega$ is stitches per 10 mm, and L is the stitch length. The ballute will experience a drag force of 481.9 N (49.1 kg). This paired with a high factor of safety of 2.5 will result in a required strength of 100 N per shroud line attachment. With a 12 N polyester thread, and a 2.6 mm stitch length the required total length of stitches per attachment must be...

$$
L = \frac{100}{(1.5)(12)(3.85)} = 1.45 mm
$$

This is quite small so a double row of cross stitches will suffice. Below are images of the completed setup.


<img src="manufacturing_imgs/skirt_sew_rows.jpg" alt="Skirt attachment sewing" height="400">


<img src="manufacturing_imgs/skirt_tab.jpg" alt="Skirt attachment tab" height="400">

The skirt was then hemmed with a strip of polyester webbing.


<img src="manufacturing_imgs/skirt_hem.jpg" alt="Skirt hem" height="400">
  

