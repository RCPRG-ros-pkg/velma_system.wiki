Welcome to the velma_system wiki!

This is the central repository for WUT Velma robot.
It contains packages with source code and specification of the system.
The system is generated using [FABRIC](https://github.com/RCPRG-ros-pkg/agent_orocos/wiki).

The control system of Velma robot is a complex, hierarchical structure.
It is based on the Embodied Agent specification method developed at [Institute of Control & Computation Engineering at WARSAW UNIVERSITY OF TECHNOLOGY](https://www.robotyka.ia.pw.edu.pl/).

# Structure of the system

The control system consists of four abstraction levels. Each level contains at least one subsystem. On the implementation level, subsystems are separate processes in operating system. Such distributed structure has some advantages:
* subsystems can be easily replaced, if the replacements have the same communication buffers; in particular, hardware-operating subsystems can be replaced with simulation subsystem, thus both real-hardware and simulated systems share utmost,
* critical error in one subsystem does not affect other subsystems, and they can react adequately to keep proper operation of the system,
* lower subsystems in the hierarchy are simpler and thus more error proof, they can react immediately to errors in upper subsystems.

The structure of the simulated system is:

[[https://github.com/RCPRG-ros-pkg/velma_system/blob/master/doc/system.dot.png|alt=simulated system]]

The structure of the real-hardware system is similar:

[[https://github.com/RCPRG-ros-pkg/velma_system/blob/master/doc/system_hw.dot.png|alt=real-hardware system]]

The only difference between them is in the lowest level of abstraction.
Subsystems that communicate with hardware are exchangeable with one subsystem that simulates the whole robot.

## Behaviors
Each subsystem realizes one or multiple behaviors. The behavior switching is governed by a Finite State Machine (FSM), so that one behavior can be executed in one or multiple states.

FSM of velma_core_ve_body subsystem:

[[https://github.com/RCPRG-ros-pkg/velma_system/blob/master/doc/velma_core_ve_body_fsm.png|alt=FSM of velma_core_ve_body subsystem]]

FSM of velma_core_cs subsystem:

[[https://github.com/RCPRG-ros-pkg/velma_system/blob/master/doc/velma_core_cs_fsm.png|alt=FSM of velma_core_cs subsystem]]
