# Journal
All journal entries were migrated from Hack Club to GitHub on August 19, 2026

# Journal Entry One: First Three Days
Hey everybody! After talking with a friend who goes to KSU, I thought it would be really cool to build my own axial flux motor. Here's an overview of my first three days. Enjoy!

## Day One: Saturday, December 6, 2025 (5 hours)
### Part One: Research
I began the first day knowing nothing about axial flux motors, except for the fact that they are increasing in popularity. I started by doing some research to figure out what they are and how they work. Here is what is learned:

**The Induction Motor**

<img width="320" height="242" alt="image" src="https://github.com/user-attachments/assets/59195ea0-48e6-4cb1-be3e-940c7feaf9de" />

[Image Source](https://www.mangoengineer.in/2020/11/induction-machine.html)

- Traditional induction motors feature a circular rotor (rotating part)
  in the center, and a circular stator (stationary part) around the rotor

- They work due to the properties of electricity and magnetism

  1. The stator creates a rotating magnetic field perpendicular to
     the axis of rotation
  2. The rotating magnetic field induces a current in copper coils on
     the rotor
  3. The rotor's coils begin to generate their own magnetic fields
  4. The coils' magnetic fields interact with the magnetic fields of
     the stator, causing rotation

- Induction motors work well, but they are not compact because the
  stator must have a larger diameter than the rotor

**The Axial Flux Motor**

<img width="500" height="415" alt="image" src="https://github.com/user-attachments/assets/118e483f-46f7-460b-8994-528e592a94be" />

[Image Source](https://www.tandfonline.com/doi/full/10.1080/01430750.2024.2370850)

- In an axial flux motor, the rotors and stator are stacked on top of
  each other

- Common configurations include rotor -> stator -> rotor OR stator ->
  rotor -> stator

  - I will be using the first configuration

- The rotors contain permanent magnets, while the stator contains
  copper coils

- The design of an axial flux motor allows it to be much more compact,
  with a pancake form factor

- AFMs work based on similar principles to the induction motor

  1. Voltage is supplied to some of the copper coils, leading to
     those coils creating a magnetic field parallel to the axis of
     rotation
  2. The permanent magnets on the rotor rotate to line up with the
     coils' magnetic fields
  3. The voltage is switched to a different set of coils to keep the
     rotors moving

In conclusion, axial flux motors are more compact and efficient than
induction motors, at the cost of being more difficult to manufacture.

With this knowledge, I decided to start by designing the rotors in
OnShape, my CAD program of choice.

### Part Two: Designing the Rotors
The rotors of an axial flux motor are simply circles with permanent magnets. I chose to use 12 magnets on each rotor, with each magnet being 1" x 1/2". The magnets are fastened into packets within the rotor so that they are flush with the rotor. Each rotor connects to the 1/4" shaft using a face-mounted shaft collar. I used McMaster-Carr to find the dimensions of parts I would need, such as the shaft collar, the shaft, and the magnets. I experimented with both circular and rectangular magnets, but ended up going with the rectangular ones as they produce a more consistent magnetic field.

<img width="830" height="719" alt="image" src="https://github.com/user-attachments/assets/978111bb-4924-40a4-aee4-8252fe2be618" />

<img width="1450" height="841" alt="image" src="https://github.com/user-attachments/assets/037071e9-a709-4857-9719-5c9cb756cf86" />

## Day Two: Sunday, December 9, 2025 (3 hours)

### Designing the Stator

The stator is the stationary part of the motor, which is used to generate temporary magnetic fields that influence the permanent magnets on the rotors. These temporary magnetic fields are created by passing current through a coil of wire. I decided to have 9 of these coils on the stator, in order to have a 3:4 ratio of stator coils to rotor magnets. Each coil will have 70 loops of copper wire, and I modeled these coils in OnShape as solid orange wedges. The stator also has four tabs on the edges, which were included in order to fix the stator to the motor housing.

<img width="1199" height="720" alt="image" src="https://github.com/user-attachments/assets/54c93664-d773-4459-bf85-473909fff02f" />

## Day Three: Monday, December 10, 2025 (8 hours)

### Part One: Designing the Housing

Now that the main parts of the motor were done (the rotors and stator), I began to work on the housing. This housing will be 3D printed out of a strong material such as ASA so that it will be cheap to manufacture while still being able to withstand the temperature and forces of the motor. The housing is designed in two parts, and 4-40 bolts/threaded inserts are used to connect these parts together. The housing also features eight mounting holes that can be used to attach the motor to any surface.

<img width="1082" height="768" alt="image" src="https://github.com/user-attachments/assets/ba9d5640-b9ea-4347-bb54-6d4d9b45025c" />

<img width="1066" height="889" alt="image" src="https://github.com/user-attachments/assets/67ecf0dd-79bd-4d35-a427-c7c3572aee5e" />

### Part Two: Assembly

It was now finally time to assemble all of the parts I created. This process was, for the most part, straightforward. However, the key consideration that affected every design choice during assembly was that the rotors and the shaft must rotate, while the stator must remain stationary. This is done by bolting the stator to the ABS housing. The shaft passes through the stator via a bearing, allowing the shaft to rotate without the stator rotating too. The shaft then passes through the top of the housing via another bearing. On both sides of this bearing, a shaft collar holds the shaft in place so that it is constrained axially. The result of all of that is that the rotors are able to rotate smoothly without the stator or the housing interfering.

<img width="956" height="588" alt="image" src="https://github.com/user-attachments/assets/7239a681-7c91-453e-91df-3b323aa07914" />

<img width="917" height="557" alt="image" src="https://github.com/user-attachments/assets/16cbb163-f1f9-4799-8137-1ee0acb1d12c" />

<img width="974" height="581" alt="image" src="https://github.com/user-attachments/assets/48a745e1-d81e-4291-a33b-9cdc07e6bc8a" />

<img width="1012" height="787" alt="image" src="https://github.com/user-attachments/assets/83675cc9-402a-4c69-88bb-14eca2c0b84e" />

### Part Three: BOM + Optimization

With the CAD done, I decided to create a formal bill of materials for the motor using the McMaster-Carr listings that I based the CAD on. However, before I could even finish the BOM, the total cost of the motor had already gone up to over $600!

<img width="1517" height="768" alt="image" src="https://github.com/user-attachments/assets/bb7f9b11-7314-4e2f-b599-cd4f43da595f" />

This high cost came from the fact that while McMaster-Carr is amazing for finding very specific parts, it usually has severely inflated prices. For example, aluminum is over 25x more expensive on McMaster-Carr compared to Amazon. I began to go through my BOM and replace each McMaster-Carr part with a cheaper alternative on Amazon. The change in parts meant that I had to change a few minor things on my CAD model, such as replacing the face-mounted shaft collars with shaft hubs. However, these changes were well worth it for the immense cost savings. After the changes, the new total cost was $191.52.

<img width="1543" height="441" alt="image" src="https://github.com/user-attachments/assets/31ea8a26-99cc-41d9-af3a-c922c159ec0a" />

## Moving Forward

There are still a few things for me to do before ordering all of the parts
and manufacturing the motor.

- Update the CAD to fit the new BOM
- Run mechanical FEA simulations to make sure the motor can
  withstand its forces
- Run an electromechanical simulation to estimate the motor's
  torque, current draw, etc.
- Get feedback on my designs from someone who knows more about
  AFMs than I do
- Figure out the electronics for controlling the motor

Thank you for following me on my engineering journey. Have a wonderful
day!

# Journal Entry Two: Managing the Air Gap
Since my last journal entry, I began to look further into what affects the performance of an axial flux motor. Some of these factors included the strength of the magnets, the number of copper coils, and the voltage/current. Because this is a hobbyist build, most of my choices for these factors were influenced by the goal of keeping a reasonable price, not the goal of gaining maximum power. However, one extremely significant factor in the motor's torque that I could reasonably optimize for is the air gap. 
## Part One: The Air Gap
In an axial flux motor, the stator is sandwiched between two rotors. The axial distance between the rotor and the stator is known as the air gap. Because air has a significantly larger reluctance (the magnetism version of resistance) compared to aluminum, the air gap becomes the limiting factor in the magnetic flux density of the motor. This means that small changes in the air gap can lead to significant increases in torque. My original design had an air gap of 0.05", which was very high compared to most AFMs and would result in extremely low torque. After making this realization, my focus went to minimizing the air gap.

<img width="600" height="499" alt="image" src="https://github.com/user-attachments/assets/a183f7a3-022e-4576-9db8-c0f04a0c824a" />

The above image shows a two-stator one-rotor motor, which is different from my two-rotor one-stator design. However, the idea of the air gap is still the same, and it can be seen as "g" in the image.

[Image Source](https://onlinelibrary.wiley.com/doi/10.1155/2021/7683715)
## Part Two: The Shaft Collars
The first major decision affected by the air gap is how the rotors are mounted to the axle. My original design used face-mounted shaft collars from McMaster-Carr. However, since each of these shaft collars is $22 and I would need two of them, I decided to switch to flanged shaft hubs. These were significantly cheaper as they could be found on Amazon. However, the hubs were much taller than the shaft collar. In order to keep the air gap small, I needed the mounting solution to be flush with the aluminum of the rotor. This meant that in order to use the shaft hubs, I would either have to increase the air gap (which makes the motor significantly less powerful) or increase the thickness of the rotors (which would increase the cost). Thus, I found that, unfortunately, the only solution was to continue using the expensive shaft collars from McMaster-Carr. If anyone reading this knows of a cheaper alternative, please contact me (joel.biswas11@gmail.com)

<img width="830" height="361" alt="image" src="https://github.com/user-attachments/assets/c33e061d-c272-4786-986b-27ec1fde2b40" />

<img width="1179" height="632" alt="image" src="https://github.com/user-attachments/assets/ef2b260e-4d63-4537-af46-6958dc7b1009" />
## Part Three: Fusion 360
Next, I had to figure out what air gap to use, since 0.05" was too high. I decided to do some research into what the limiting factor is for the air gap. I found that axial flux motors often suffer from significant axial forces. These are magnetic forces that pull the permanent magnets in the rotor towards the coils of the stator. These forces can cause elastic deformation of the rotors. If the air gap is too small, the elastic deformation causes the rotor and stator to collide, essentially destroying the motor. Thus, in order to determine what air gap to use, I had to determine how much elastic deformation would take place. Unfortunately, OnShape does not offer the ability to run FEA (Finite Element Analysis) Simulations on the education plan. This meant that I had to activate a free trial of Fusion 360 and transfer all of my work over in order to run simulations.

This step took me a long time as 1) I had never used Fusion 360 before, and 2) my laptop struggles A LOT to run Fusion 360. After downloading the software, I spent a while understanding how different concepts in Onshape, such as groups and mates, translate into Fusion 360. Ultimately, I was able to reassemble my full model in Fusion 360 and begin simulations.
## Part Four: Simulation
The primary simulation I needed to run was a static stress analysis of axial forces on one of the rotor plates. I decided to estimate a 1000N axial force on the rotor, which is likely significantly greater than the actual axial forces. I analyzed three different results from the study: safety factor, strain, and displacement. The first two simply told me that the motor would not tear itself apart, which was not extremely surprising. However, the displacement analysis gave me a lot of information. The maximum displacement of the rotor was 0.006". I decided to have the air gap be about 2x this value, to ensure that there are no problems. This meant an air gap of 0.012, which was significantly better than the 0.05" I had before. This meant I had essentially multiplied the torque output by 4.

<img width="1438" height="731" alt="image" src="https://github.com/user-attachments/assets/7b584824-5fd1-47ad-9770-0e58f1534976" />

<img width="1413" height="689" alt="image" src="https://github.com/user-attachments/assets/ecdf0388-6f94-4191-91e7-33b0b8bc06d3" />

<img width="1529" height="721" alt="image" src="https://github.com/user-attachments/assets/61ed6a4b-dc6c-4216-abff-4057ffe319f9" />

[1000N_Deformation](https://github.com/user-attachments/assets/401e5a88-8eef-4eea-ac4e-8e08dca99728)




