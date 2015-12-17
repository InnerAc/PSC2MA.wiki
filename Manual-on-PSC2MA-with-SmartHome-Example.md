# Welcome to the PSC2MA wiki!
## Manual on PSC2MA with SmartHome Example
This manual is an instruction about how to use the PSC2MA tool we have developed to automatically generate game-based monitors for OSGi applications. We are going to show you step by step on how to generate a Multi-Valued according to the .psc file you have designed, and to generate the AOP codes from the Multi-Valued generated before. Here’s the main flow of this manual: step 1 and step 2 describe how to draw a .psc file; step 3 is the operator to generate Multi-Valued; step 4 transfers the Multi-Valued Automata into AspectJ codes.
### Step1:New a project file
Let’s open the application and create a new project to save the .psc file, here we use the name SmartHome. Then, create a .psc file named 'SmartHome' in the project SmartHome.
![start PSC2MA](http://i12.tietuku.com/fbf60e0f83b91910s.png)
![create project](http://i12.tietuku.com/1ee95532ea7cf572s.png)
![create psc file](http://i12.tietuku.com/b01bbad0530a205ds.png)

### Step2:draw the psc
![draw the psc](http://i12.tietuku.com/25e1358ab0f4350cs.png)

### Step3:Generating Multi-Valued
Before you transform your .psc file into Multi-Valued, the save operation is necessary (crtl +s or the save button on toolbar). Then you can choose the menu Transfer (T) on the menu bar and select the selection called ‘PSC to Multi-Valued’. Finally the results will be displayed in the Multi-Valued viewer, simultaneously the time of this process took show in the console viewer.
![generating Multi-Valued](http://i12.tietuku.com/0d60449df26062bds.png)

### Step4:Generating the AOP codes
Finally, we will transform the Multi-Valued into our AOP codes. By the way, the given Multi-Valued is able to directly transfer to AOP codes rather than have to start from drawing the psc step by step. This operator is like the operator transforming psc to Multi-Valued. Choosing the menu Transfer (T) on the menu bar and select the selection called ‘MA to AOP’. The results will exhaust in console where ever display the time taken by geting Multi-Valued from PSC.
![generating AOP](http://i12.tietuku.com/77a8cd22e13864b6s.png)