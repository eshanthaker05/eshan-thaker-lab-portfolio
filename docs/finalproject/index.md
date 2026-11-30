# Final Project – [Topic]

**Objective** Solve a real world problem that you, a friend, or a family member personally experience using two of the three manufacturing processes covered during the semester. 

## Research

**Spiral Design Process:** 

The spiral design process is a risk-driven approach to solving problems in which a prototype undergoes repeated cycles, reducing risk with each iteration. This process is primarily made of four distint parts: planning, risk analysis, engineering, and evaluation. 

Planning: In this phase, the objectives, requirments, and constraints are laid out for a project. 

Risk Analysis: In this phase, technical and financial risks are identified and alternatives are planned out. 

Engineering: In this phase, a prototype is design and built based off the requirements and risks identified in previous phases.  

Evaluation: In this phase, results are reviewed for possible improvements. 

To successfully use the spiral design process, a prototype will likely go be put through multiple cycles until a final product is produced. 

**FDM Anisotropic:**

Fused Deposition Modeling (FDM) inherently produces anisotropic parts because it prints objects layer by layer. These layers are not bonded together, making the object weak against loads parallel to the layers. This can affect the performance of the printed object depending on which way its orientated and how loads are applied. This effect can be mitigated by printing the object in a way that ensures the load will be applied perpendicular to the printed layers. In my prototype, the weight of the phone is not strong enough to deform the part when applied perpendicular to the layers. 

**SLA Shrinkage:**

Resin printed parts have a high accuracy, but the shrinkage from the printing process must be accounted for. Parts can shrink anywhere from 7% to 11% during the process. Unlike FDM printers, resin printers chemically bond the layers of the print, making the final object isotropic. This makes it easier to orient an object when printing. Once printed, the object must be washed in an alcohol bath and the supports must be scrapped off. 

**Laser Cut Kerf:**

Laser cutting kerf is the difference between the nominal dimensions and the actual dimensions of a laser cut part. To determine the kerf, you must measure the dimensions of a test strip of wood and compare it to the nominal dimensions. Once the kerf has been established, you can use it to modify the prototype dimensions so that its actual dimensions work well for the design. For my prototype, I used the kerf found in Lab 9. 

## Part 1: Rough Prototype

### Potential Problems 

**Problem 1:** Wire Organizer

When working at my desk, its not uncommon to see a tangled mess of chargers lying off to the side. Whenever I straighten them out, they usually end up tangled again within a few days, making me less inclined to untangle them again. A potential fix for this is to have a holder attached to the side of my desk with holes/slots for each necessary charger. This would make my space a lot more tidy and save me the headache of having to look at a growing amalgamation of wires as I work.  

**Problem 2:** Phone Stand

I like to watch Youtube on my phone when eating lunch at my home. The problem with this is that I have nothing to prop up my phone with, whether I'm at my apartment or out and about. This gets super annoying because I often resort to using my waterbottle to prop up my phone, making it inaccessible during my meal. Also, the lack of friction between the table and my phone makes it easy for it to slide flat. A phone stand would completely solve this problem and make eating meals less of a hassle. 

**Problem 3:** Car Phone Stand

My brother got me a phone stand to put in my car for when I need directions and it worked perfectly for a while. Over the summer, the heat from the sunlight melted the bottom of the stand, making it almost impossbile for it to stick to the dashboard. I've resorted to sticking my phone in the cup holder and looking at the directions like that, but this can be dangerous while driving. A newly designed phone case would solve this problem and would probably last until summer, at which point its possible it may melt like the previous one. 

### Selected Problem

I ended up going with Problem 2: Phone Stand because it is the problem I most often deal with in my day-to-day life. Having to adjust my phone with food on my hands really annoys me and wastes my time. Another reason I chose this project is because I've actually done this project before in a previous lab, but it didn't turn out the way I wanted it to. I never got a chance to fix my mistakes and solve a problem I regularly encounter, so I decided to take this opportunity to do just that. 

### Video 

insert video here

### Concept Development

I started by reviewing my design process from when I originally made a phone stand and analyzing what went wrong. First and foremost, I measured all the relevent dimensions of my current phone case using a caliper, unlike last time where I used a ruler to only measure the length, width, and height. Documentation of the measurements being taken using the caliper are shown below. Underneath the images is a list of the newly measured values in order of the image. 

**Height**

<img width="476" height="357" alt="IMG_3379" src="https://github.com/user-attachments/assets/3aca69d3-c5af-4625-9b57-2c8b1823af61" />

**Width**

<img width="476" height="357" alt="IMG_3380" src="https://github.com/user-attachments/assets/4b00745b-11f1-410b-ac0e-6c2fc7d0464e" />

**Thickness**

<img width="476" height="357" alt="IMG_3381" src="https://github.com/user-attachments/assets/7f106383-ee12-4b0d-8fc7-a9a6fe9f8b9a" />

**Power Button Width**

<img width="476" height="357" alt="IMG_3383" src="https://github.com/user-attachments/assets/4d41cf46-cc7c-451b-b3ee-697c6607fd9f" />

**Power Button Length From Side**

<img width="476" height="357" alt="IMG_3384" src="https://github.com/user-attachments/assets/0cb11d1e-eedd-4e6d-bc8c-4d0765cb6aec" />

**Volume Button Width**

<img width="476" height="357" alt="IMG_3385" src="https://github.com/user-attachments/assets/2fa4e17c-7b8c-410c-9de5-d2e68feedd2f" />

**Volume Buttons Width From Side**

<img width="476" height="357" alt="IMG_3386" src="https://github.com/user-attachments/assets/3ef6656e-52a5-46b7-9979-b0b2350fb159" />

**Camera Slot Length**

<img width="476" height="357" alt="IMG_3387" src="https://github.com/user-attachments/assets/d4527e1f-a09d-4656-9c34-778da7096da7" />

**Height:** 150.42 mm (I estimated this one a little because the caliper only measured up to 15 cm)

**Width:** 75.03 mm

**Thickness:** 13.72 mm

**Power Button Width (Wp):** 18.91 mm

**Power Button Length From Side (Lp):** 48.34 mm

**Volume Buttons Width (Wv):** 37.30 mm

**Volume Buttons Length From Side (Lv):** 33.53 mm

**Camera Slot Length (Lc):** 48.84 mm

Using these dimensions, I updated the dimensions of my original phone stand design from Lab 8 and fixed my mistake of removing half of the base. This was relatively easy since I just had to change the existing CAD files from the last time I designed this artifact. I also planned on laser cutting a piece of wood and inserting it into the back for extra support. I ended up changing the way I did this and will explain that later. 

<img width="571" height="428" alt="IMG_3402" src="https://github.com/user-attachments/assets/b44dea35-23ff-4d05-b310-2744d7f2f6d6" />

<img width="571" height="428" alt="IMG_3404" src="https://github.com/user-attachments/assets/e47ea458-6b4a-46a0-851a-89e8d07a8b0d" />

The images above show the parts of the prototype being printed. 

<img width="513" height="287" alt="IMG_3486" src="https://github.com/user-attachments/assets/c177886c-a624-4947-8bf3-404e47fef0a4" />

This is what the artifact looked like with all the pieces laid out. The parts were attached together using snap fits with a slightly higher tolerance to allow rotational motion so that the angle of the phone could be adjusted. 

### Part 2: Optimize Prototype

