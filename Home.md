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
