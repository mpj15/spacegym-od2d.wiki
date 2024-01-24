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

There are also two tables on the side of the board that tell you the current position of each satellite, along with its fuel and ammo status.  

## Engagement Phase 

In the engagement phase, which occurs after both players have completed their movement phase, you can act against your opponent. These actions can only be completed if you are in the same or an adjacent sector as one of your opponent's satellites. Actions directed diagonally are illegal.  

The three actions you can complete are **Guard, Shoot, and Collide**. The success of these actions depends on the probabilities shown in the tables on the next page. The game processes the engagement outcomes in the following order.  

* **Guard** – This action allows a Bludger to protect its Seeker from enemy fire. If the enemy successfully shoots at a Seeker, the Bludger protecting the Seeker is destroyed instead of the Seeker. Guarding takes fuel even if the target satellite is not attacked. Guarding, even if it is unsuccessful, moves your Bludger into the guarded square. 

If multiple shots are taken at a guarded Seeker, the probability that the guard is successful is changed by (𝑝𝑟𝑜𝑏𝑎𝑏𝑖𝑙𝑖𝑡𝑦 𝑜𝑓 𝑔𝑢𝑎𝑟𝑑)∗0.5𝑛−1, where n is the number of shots taken at the Seeker. In essence, the more times the Seeker is shot at, the less likely guard will be a successful move. 

* **Shoot** – This action uses a satellite's single ammo against an enemy satellite. If successful, the opponent satellite will be shot down, and your satellite with survive this engagement. If unsuccessful, your satellite will still lose its ammo.  

* **Collide** – This action allows you to have one of your own satellites collide with an enemy satellite. If successful, both your satellite and the enemy satellite will be destroyed. If unsuccessful, your satellite will now be in the sector of the enemy satellite it targeted.  

The following tables show the fuel costs associated with different engagement actions for the same and adjacent sectors, and the probability of success of these actions, respectively.  

| Actions WITHIN a Sector | Fuel Cost | Actions against an ADJACENT sector | Fuel Cost |
| --- | --- | --- | --- |
| Shoot | 5 | Shoot | 7 |
| Collide | 20 | Collide | 30 |
| Guard | 5 | Guard | 10 |

| Actions WITHIN a Sector | Probability of Success | Actions against an ADJACENT Sector | Probability of Success |
| --- | --- | --- | --- |
| No-Op | 1.0 | No-Op | 1.0 |
| Shoot | 0.7 | Shoot | 0.3 |
| Collide | 0.8 | Collide | 0.4 |
| Guard | 0.9 | Guard | 0.5 |