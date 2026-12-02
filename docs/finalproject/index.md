# Final Project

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

<iframe
  width="560"
  height="315"
  src="https://www.youtube.com/embed/px_y6frDd-4"
  title="YouTube video player"
  frameborder="0"
  allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
  referrerpolicy="strict-origin-when-cross-origin"
  allowfullscreen>
</iframe>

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

<img width="1535" height="1969" alt="IMG_0042" src="https://github.com/user-attachments/assets/b799ac3e-dc08-4943-903e-2c572f429e8e" />

Using these dimensions, I updated the dimensions of my original phone stand sketches from Lab 8 (shown above) and fixed my mistake of removing half of the base. This was relatively easy since I just had to change the existing CAD files from the last time I designed this artifact. I also planned on laser cutting a piece of wood and inserting it into the back for extra support. I ended up changing the way I did this and will explain that later. 

<img width="571" height="428" alt="IMG_3402" src="https://github.com/user-attachments/assets/b44dea35-23ff-4d05-b310-2744d7f2f6d6" />

<img width="571" height="428" alt="IMG_3404" src="https://github.com/user-attachments/assets/e47ea458-6b4a-46a0-851a-89e8d07a8b0d" />

The images above show the parts of the prototype being printed. 

<img width="513" height="287" alt="IMG_3486" src="https://github.com/user-attachments/assets/c177886c-a624-4947-8bf3-404e47fef0a4" />

This is what the artifact looked like with all the pieces laid out. The parts were attached together using snap fits with a slightly higher tolerance to allow rotational motion so that the angle of the phone could be adjusted. 

## Part 2: Optimize Prototype

### Feedback 

Unfortunately, I was unable to make it to class the day we did peer evaluations, so I obtained my feedback outside of class using the feedback questions posted on Canvas. The responses to those questions are listed below. 

**Clarity:** Yes, its easy to tell what the product is meant for. 

**Functionality:** Proposed solution seems practical, but tolerances need to be tigher. 

**Creativity:** Creative aspect can be improved (maybe by allowing user to adjust angle of phone).

**User Experience:** Product is hard to move around without breaking it 

**Iteration Focus:** Focus on improving sturdiness and its ability to be moved without breaking

### Refinement 

I decided to completely change the design of my phone stand for a couple reasons. Firstly, it still wasn't as sturdy as I wanted it to be so that I can move it around with my phone and not break. Second, it didn't feel satisfying enough to only change a couple dimensions in the original design and call it a day. 

I created the new design below based on the feedback I received, prioritizing lower costs and sturdiness of my artifact.  

**Sketches**

<img width="1518" height="1939" alt="IMG_0040" src="https://github.com/user-attachments/assets/a799ea3d-d5e5-4faf-bde3-1f7e60588188" />

<img width="1520" height="1968" alt="IMG_0041" src="https://github.com/user-attachments/assets/e33729ca-6c25-4c88-a35a-5310d7749e1e" />

I modified the original sketches of my artifact and color coded each part. I also calculated a rough estimate of the angle of tilt of the phone, based on the lengths of each part. 

**Holder**

<img width="1415" height="775" alt="Screenshot 2026-11-23 185546" src="https://github.com/user-attachments/assets/364cb790-129b-4c97-a265-ed25468013b2" />

I began by inputting all the measured values from Part I so I could parametrically model my artifact. 

<img width="792" height="453" alt="Screenshot 2026-11-23 194353" src="https://github.com/user-attachments/assets/be0bc152-3d26-4774-8e70-7f8cae506530" />

Using the relations tab, I modeled the holder to look like the image above. It fit the dimensions of my phone and was a fully connected base. 

<img width="1017" height="515" alt="Screenshot 2026-11-23 194811" src="https://github.com/user-attachments/assets/a529f439-fe00-481e-bea2-5a86bd80f2aa" />

Next, I added a small hole on the top that completely went through the material and a small hole on the bottom that only partially went through the material. This hole is where I planned on inserting a laser cut piece of wood to support the phone. I removed the four squares from my original prototype because they weren't sturdy enough. I based these dimensions on the kerf of the wood tab in Lab 8. 

<img width="748" height="346" alt="Screenshot 2026-11-23 210458" src="https://github.com/user-attachments/assets/f2b33b2b-a30a-4572-80a8-78d38b7425c3" />

<img width="708" height="450" alt="Screenshot 2026-11-23 210552" src="https://github.com/user-attachments/assets/d758ba7b-4f6d-4f78-9c38-a425962323b7" />

Next I sketched and extruded a pin onto the side. I chose to do this because I wanted to connect all my pieces using sliding fits. Unlike my prototype, which used snap fits, I though sliding fits would be easier to model and less likely to come apart if I were to move the finished object with the phone inside. 

<img width="712" height="357" alt="Screenshot 2026-11-23 210706" src="https://github.com/user-attachments/assets/b9edaf4e-694e-47bc-8fda-dfdb4bba5f35" />

I then extruded the same pin onto the other side of the holder to ensure symmetry. 

**Base**

<img width="617" height="220" alt="Screenshot 2026-11-23 220131" src="https://github.com/user-attachments/assets/7cf348ab-3587-459d-97a6-67e14d999247" />

Moving on to the base, I used the previously inputted parameters to extude a rectangular piece. 

<img width="487" height="505" alt="Screenshot 2026-11-23 221439" src="https://github.com/user-attachments/assets/f5de7e7a-4ac5-4a9e-9942-f43fc1aae211" />

Next, I cut away material from the piece so that the pins of the holder can slide into place. 

<img width="720" height="451" alt="Screenshot 2026-11-23 221503" src="https://github.com/user-attachments/assets/1c64048b-fdab-4928-8fdf-b0719e9954b9" />

Then I raised the height of the two ends so that when the holder rotates, it doesn't get caught on the base itself. 

<img width="625" height="332" alt="Screenshot 2026-11-23 221543" src="https://github.com/user-attachments/assets/7bfd9e62-0098-4d68-a100-be0de4aa27a3" />

I also added smoothed the edges of the female sliding part to make it easier to fit the holder in.

<img width="767" height="442" alt="Screenshot 2026-11-23 230429" src="https://github.com/user-attachments/assets/bd3a7e57-3da3-4a1d-993b-5bb637dfc4c1" />

Next, I extruded a part from the center based on the calculations shown in concept development. I wanted the angle the phone makes to be around 45 degrees. 

<img width="861" height="466" alt="Screenshot 2026-11-23 231523" src="https://github.com/user-attachments/assets/8541f3e5-bffc-439c-8118-3fdeec059755" />

Then, I added pins to the sides of the extruded part with dimensions identical to those on the holder for simplicity's sake. This is where I planned on attaching the arm to the base. 

**Arm**

<img width="310" height="435" alt="Screenshot 2026-11-23 235423" src="https://github.com/user-attachments/assets/f95591d4-a98d-425a-b399-17d02eab364c" />

Moving on to the arm, I extruded a rectangle as shown above. 

<img width="351" height="292" alt="Screenshot 2026-11-24 001531" src="https://github.com/user-attachments/assets/15553506-d5ca-44eb-8060-0898209fd992" />

<img width="640" height="530" alt="Screenshot 2026-11-24 001649" src="https://github.com/user-attachments/assets/63fc877e-cc70-426e-910d-8b1e91215b6e" />

Based on the dimensions of the pins on the base, I sketched and extruded two parts on the arm. 

<img width="557" height="401" alt="Screenshot 2026-11-24 002610" src="https://github.com/user-attachments/assets/6daba0a5-475c-4415-82e2-f652da19ff02" />

On these parts, I cut away the area where the pins were going to slide into. I made sure to smoothen the edges to not only make it easier to slide, but also make the printing process quicker and easier. 

<img width="615" height="576" alt="Screenshot 2026-11-24 004228" src="https://github.com/user-attachments/assets/fad9e7d4-3d48-4382-9298-ca141a22ae37" />

Lastly, I added a part on the top of the arm where the holder is meant to rest. 


<img width="5712" height="4284" alt="IMG_3400" src="https://github.com/user-attachments/assets/6ec8a2f6-a916-4b17-a0de-0e59101bd8d9" />

<img width="5712" height="4284" alt="IMG_3394" src="https://github.com/user-attachments/assets/5bde9b19-c3c3-4917-8c31-aa7e98f0365b" />

<img width="5712" height="4284" alt="IMG_3391" src="https://github.com/user-attachments/assets/058b7d0f-dacc-445e-b438-b614c46f9cde" />

<img width="4284" height="5712" alt="IMG_3408" src="https://github.com/user-attachments/assets/43de4da1-f054-49fd-b4c9-075f35bd9f5b" />

I printed the newly designed parts and laser cut the phone back support. 

<img width="5712" height="4284" alt="IMG_3410" src="https://github.com/user-attachments/assets/f77a6e25-a7ee-4d84-9068-79f23d6a4b1b" />

<img width="5712" height="4284" alt="IMG_3409" src="https://github.com/user-attachments/assets/9639b7e7-9162-415d-ac08-6e6107168982" />

I laid out my parts, then assembled them as seen in the images above. My phone case fit snugly into the holder and the sliding fits provided extra support while still allowing the holder to rotate. 

### CAD Files 

[Base](https://drive.google.com/file/d/1FIBCXIehM6D7TiL3zaYhxOGNF1-tI8vp/view?usp=sharing)

## Final Video 

<iframe
  width="560"
  height="315"
  src="https://www.youtube.com/embed/S2O4CRXRkQM"
  title="YouTube video player"
  frameborder="0"
  allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
  referrerpolicy="strict-origin-when-cross-origin"
  allowfullscreen>
</iframe>

## One-Slide Presentation 

<img width="975" height="548" alt="Screenshot 2026-12-02 153120" src="https://github.com/user-attachments/assets/64985a2b-9ce0-4400-8b2c-003d4398ba08" />

## Lessons Learned 

This project was a culmination of the skills I learned throughout this semester. I learned how to use the FDM printer and the laser cutter in tandem to solve a problem. Specifically, I learned to factor in the kerf length when calculating the dimensions of the FDM printed parts. 

**Total Time Spent:** 7 hours 












