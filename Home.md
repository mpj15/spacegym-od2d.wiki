Welcome to the spacegym-od2d wiki!

# Introduction 

Orbit Defender 2-D (OD2D) is a two-dimensional board game style game for modeling non-cooperative satellite interactions. The game was developed originally by Massachusetts Institute of Technology Lincoln Laboratory (MITLL). The original game code can be found on GitHub here: https://github.com/mit-ll/spacegym-od2d 

This game models a situation in which two opposing groups each have a geo-satellite (Seeker) that needs to complete its mission for Earth. There are also ten smaller satellites (Bludgers) that can be used to attack the opposing geo-satellite and defend their own to complete the objective of the game. 

# Setup & Objective 

The setup is fixed at the beginning of the game. Both players have the same initial conditions.  

## Board Setup  

The five concentric circles represent the five different orbits. To represent the increase in time it takes to complete one revolution in an orbit farther from the earth, the higher orbits have more sectors and the lower orbits have less sectors. All sectors are numbered to distinguish satellite locations.  

## Tokens 

The pink satellites (Beta) represent your fleet, and the blue satellites represent the opposing fleet (Alpha). The larger, square satellites represent each player’s “Seeker” (labeled 0), and the ten smaller satellites represent the “Bludgers” (labeled 1-10). Each Seeker and two of the player’s Bludgers lie within a highlighted sector at the beginning of the game. This highlighted sector we will refer to as the goal sector.  

## Objective 

To score the most points. Gain points by keeping your Seeker in the goal sector and use your Bludgers to attack and destroy the opponent’s satellites while defending your own before running out of fuel.  

# Game Play 

Each turn consists of three phases: **Movement, Engagement, and Drift**. OD2D is a simultaneous move game; that is, both players select their moves for a given turn phase independently, and then the game engine executes the moves for the phase and advances gameplay to the next phase. All moves entered are irreversible. 

The three phases are explained more in detail below.  

## Movement Phase 

In the movement phase, you can choose to individually move each satellite, including the Seeker. You may also choose to keep a satellite where it is. Note that it is beneficial to keep your Seeker in the goal sector; see Scoring for details.  

The five different actions you can take are **No-Op, Radial In, Radial Out, Prograde, and Retrograde.**

* **No-Op (NOOP)** – Short for No Operation. This keeps the satellite where it is.  

* **Radial In** – This moves the satellite into a lower orbit, i.e. the next ring of sectors that is closer to the Earth.  

* **Radial Out** – This moves the satellite into a higher orbit, i.e. the next ring of sectors that is farther from the Earth. Note that the satellite will always move to the outer sector with the lower number (the retrograde sector).  

* **Prograde** – This moves the satellite into the next sector in the same orbit, counterclockwise (up one number).  

* **Retrograde** – This moves the satellite into the previous sector in the same orbit, clockwise (down one number).  

The following table shows fuel costs associated with different movement actions. 

| Movement | Fuel Cost|
| --- | --- |
| No-Op | 0 |
| Radial In | 10 |
| Radial Out | 10 |
| Prograde | 5 |
| Retrograde | 5 |

<img width="200" alt="Screenshot 2024-01-24 at 10 30 23 AM" src="https://github.com/mpj15/spacegym-od2d/assets/156113082/8dce5ddc-da81-45da-908f-c1a0805e788c"> 
The above image shows what your terminal will look like when you start the game and enter the first movement phase. The “Token” line shows you which satellite you are selecting a movement for. The Seeker is zero, and the Bludgers are numbers one through ten. To select an action, type the corresponding number and press enter. The game will automatically send you to the movement selection for the next satellite. Continue until you have selected a movement for all of your satellites.  

There are two tables on the side of the board that tell you the current position of each satellite, along with its fuel and ammo status.  
