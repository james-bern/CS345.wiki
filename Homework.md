# part 0: about the course
* hw
    * have zero or more prior experience with digital fab or robotics
    * be willing to draw
    * be willing to do repetitive ("boring") work
    * be willing to ask questions (not asking questions can be literally dangerous; please ask questions)
    * know C or be willing to learn it quickly
        * we will call `malloc`/`calloc`, `memcpy`, `fopen`, `printf`/`sprintf`/`fprintf` like they're our best friends
        * we will make `struct`'s; lots of boring `struct`'s
        * we will use pointers
    * expect to spend 10-15 hours per week on homework
    * start homework early if you intend to finish it :)

* slides
* minimal; do NOT give the whole story (this stuff is BROAD and DEEP)

# topic: mechanical

## notes: from material to machine
* **material** is metal or plastic
* **manufacturing** (**fabrication**) means turning raw material into a **part**
* a **machine** is made from parts
* a **machine tool** (3D-printer, water jet, mill, lathe, drill press, broach, brake) is a machine for making other parts and machines
* **additive manufacturing** means adding material (glue gun, laying bricks, 3D-printer)]
* **subtractive manufacturing** (**machining**) means removing (**cutting**) material (scissors, mill, lathe, water jet)
* **assembly** means putting different parts together (into a **machine**)

### homework: load a DXF
* do NOT try to parse the entirety of the [DXF spec](http://www.relief.hu/h_dxf12.html); just parse [one of these](https://people.math.sc.edu/Burkardt/data/dxf/dxf.html) (thank you John Burkardt)
### homework: load and save an STL https://ozeki.hu/p_1116-sample-stl-files-you-can-use-for-testing.html

## the power of digital manufacturing (from geometry to part)
* **geometry** is the shape of a part
* **modeling** means creating geometry on the computer
* **DXF** is a file format for 2D geometry
* **STL** is a file format for 3D geometry
* **CNC (computer numerical control)** is a class of machine tools that are controlled by a computer
* **G-code** is a programming language for CNC machines
    * G-code is typically produced (semi-)automatically from geometry
* ✨ if we can model it, we can build it

3 TODO: designs, solidworks, layout, slicer, * **CAD (computer-aided design)** is the use of compute


# 2D

# 3D