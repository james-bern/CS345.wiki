```python
# TODO: review: Newton's second law F = m d2xdt2
# TODO: review: limit definition of the derivative
# TODO: review: physics update
# TODO: modeling the system
# TODO: actuator bounds
# TODO: noisy sensor # + 5 * random.randint(-1, 1)
# TODO: weight of spaceship changing as fuel is burned

from math import *
import random

##################################################
# PYGAME #########################################
##################################################

import pygame

pygame.init()
clock = pygame.time.Clock()

def begin_frame():
    pygame.display.flip()
    clock.tick(60)
    for event in pygame.event.get(): 
        if event.type == pygame.QUIT:
            return False
    screen.fill("white")
    return True


##################################################
# GRAPHICS #######################################
##################################################

BLACK = (  0,   0,   0)
RED   = (255,   0,   0)
GREEN = (  0, 255,   0)
BLUE  = (  0,   0, 255)

SCREEN_SIZE = [1024, 800]
screen = pygame.display.set_mode([SCREEN_SIZE[0], SCREEN_SIZE[1]])

def pygame_from_world(p_world):
    return [SCREEN_SIZE[0]/2 + p_world[0], SCREEN_SIZE[1]/2 - p_world[1]]

def world_from_pygame(p_pygame):
    return [-SCREEN_SIZE[0]/2 + p_pygame[0], SCREEN_SIZE[1]/2 - p_pygame[1]]

def draw_line(a_world, b_world, color = BLACK):
    pygame.draw.line(screen, color, pygame_from_world(a_world), pygame_from_world(b_world), 5)

def draw_point(p_world, color = BLACK):
    pygame.draw.circle(screen, color, pygame_from_world(p_world), 8)


##################################################
# HELPERS ########################################
##################################################

def clamp(x, A, B):
    return min(max(x, A), B)


##################################################
# APP ############################################
##################################################


timestep = 0.1

spaceship_mass = 2
gravitational_constant = 10

current_position = 350
current_velocity = 0
target_position = 100

while begin_frame():

    # TODO set the thruster force for this frame
    thruster_force = 0.0

    #############################################

    thruster_force = clamp(thruster_force, 0, 100)

    # a = F / m
    current_acceleration = -gravitational_constant + thruster_force / spaceship_mass
    # semi-implicit euler
    current_velocity += timestep * (current_acceleration)
    current_position += timestep * current_velocity

    draw_line([-1000, 0], [1000, 0])
    draw_line([-100, target_position], [100, target_position], GREEN)
    draw_point([0, current_position], BLUE)
    draw_line([0, current_position], [0, current_position - thruster_force], RED)
```

```
    v
 [ . . ] ~ robots!
 o-[_]-o
   | |                           
```
[Jim Bern](https://github.com/james-bern/website/wiki) Winter 2023-24 @ Williams College

### Links
* [Lab Open Hours](https://docs.google.com/spreadsheets/d/1eejCFBBIMhVm1kZvwK9jKQNPRs3UR_gVD4MueSi3aP8/edit?usp=sharing)
* [Lecture Videos](https://williams.hosted.panopto.com/Panopto/Pages/Sessions/List.aspx#folderID=%22a4b93f3e-8524-4990-a468-b10e01124816%22)

### Tentative Calendar

* **Homework** is released on Tuesday and is due on the following **Tuesday, in-person, at the beginning of lecture.**
* **Lectures** are Tuesday and Thursday in TCL 206 from 9:55 - 11:10 am.
* **Lab** is Tuesday in Hopper (South Science) 016 (floor 0; not floor 1; not floor 00).
    * Lab Section 03 is from 1 - 2:30 pm.
    * Lab Section 04 is from 2:30 - 4 pm.

<!-- |  4   | [arbor press, deburring tool, reamer, bearings, shafts/shoulder bolts (fidget spinner, Pantograph)                               ](HW04) |        27        |     29         | -->

| Week | Homework                                                                                                            | 🧙👩‍🔬 tue | 👨‍🏫 thu |
| :--: | :--                                                                                                                                      |  --:             |  --:           | 
|      | MECHANICAL                                                                                                                               |                  |                |
|  0   | [DXF filetype, STL filetype, (Pac-Man screesnshot, pyramid/house screenshot)                                                     ](homework-00) |                  |                |
|  1   | [callipers, dimensioned drawings, LAYOUT, OpenSCAD, Conversation, basic 3D-printing (pyramid/house, plastic puzzle pieces, names, jig, castle)](homework-01) |    Feb  6        |      8         |
|  2   | [screwdriver, pliers, screws, nuts, 3D-printing with supports, basic assembly, basic procedular generation (boxes, Lithophane, pantograph)                    ](homework-02) |        13        |     15         |
|  3   | [Solidworks (sketches--dimensions, relations, assembly--relations) (more boxes)](homework-03) |        20        |     22         |
|  4   | [breadboard, protoboard, through-hole soldering, basic KiCad (LED circuit, LED circuit board)](homework-04) |        27        |     29         |
|  5   | [Arduino, sensors, actuators (robotic desktop pet))](homework-05) |    Mar  5        |      🖼️7         |
|  6   | [](homework-06) |        12        |     14         |
|  7   |                                         |        🌞        |     🌞         |
|  8   |       |        🌞        |     🌞         |
|  9   | [bearings, tapping, advanced Conversation (lazy susan, fidget spinner part 1)](homework-09) |  Apr 2  |    4     |
| 10   | [reamer, arbor press, FK, IK (fidget spinner part 2, robot arm)](homework-10) |    9      |    11     |
| 11   | [](homework-11) |        16      |     18     |
| 12   | [smt soldering (flashlight)](homework-12) |        23    |    25         |
| 13   | [Final Project                                                                                                                   ](homework-13) |        30     |     May 2      |
| 14   | [                                                                                                                                ](homework-14) |       7    |  👻9         |

* 👨‍🏫 Lecture
* 🧙 Tutorial (bring laptop)
* 👨‍🔬 Lab (work on homework)
* 👻 final project demo
* 🖼️ class is at WCMA
* 🌞📚 no class

```diff
- NOTE: the first day of class was Wednesday, Jan 31.
```

# Syllabus

## What to Expect
* Your **final grade** is 100% Homework.
    * Homework will typically have three levels. They are intended to be completed in order. (If the A- level was fun, try the A. If the A was fun, try the A+.)
        * A-  (90): Easier project; more guided.
        * A   (95): Harder project that builds off the A-.
        * A+ (100): Open-ended mildly-terrifying project.
        * NOTE: An unsuccessful attempt at the A- will score between 0-80 points depending on how far you got.
            * If you fix it after the due date, you can score up to an 80.
    * Style
        * Straight-forward code/engineering that "gets the job done" will score the full points for its level.
        * Code/engineering that "works" but is horrifying will lose 1-20 points.
            * If you fix it, you can have all the points back.


## Books
* [FUNdaMENTALs of Design](https://pergatory.mit.edu/resources/fundamentals.html)


## Inclusivity

* Williams College values an inclusive environment, and so do I. In this class, we welcome anyone regardless of age, background, beliefs, ethnicity, gender, gender identity, gender expression, national origin, religious affiliation, sexual orientation, and other visible and non visible categories. I am available to address any questions or concerns in person or over email.

## Health and Accessibility Resources

* Students with disabilities or disabling conditions who experience barriers in this course are encouraged to contact me to discuss options for access and full course participation. The Office of Accessible Education is also available to facilitate the removal of barriers and to ensure access and reasonable accommodations.  Students with documented disabilities or disabling conditions of any kind who may need accommodations for this course or who have questions about appropriate resources are encouraged to contact the Office of Accessible Education at [oaestaff@williams.edu](mailto:oaestaff@williams.edu).
