Welcome to the velma_system wiki!

This is the central repository for WUT Velma robot.
It contains packages with source code and specification of the system.
The system is generated using [FABRIC](https://github.com/RCPRG-ros-pkg/agent_orocos/wiki).

The control system of Velma robot is a complex, hierarchical structure.
It is based on the Embodied Agent specification method developed at [Institute of Control & Computation Engineering at WARSAW UNIVERSITY OF TECHNOLOGY](https://www.robotyka.ia.pw.edu.pl/).

# Structure of the system

The control system consists of four abstraction levels. Each level contains at least one subsystem. On the implementation level, subsystems are separate processes in operating system. Such distributed structure has some advantages:
* subsystems can be easily replaced, if the replacements have the same communication buffers; in particular, hardware-operating subsystems can be replaced with simulation subsystem, thus both real-hardware and simulated systems share utmost parts,
* critical error in one subsystem does not affect other subsystems, so they can react adequately to keep proper operation of the system,
* lower subsystems in the hierarchy are simpler and thus more error proof, they can react immediately to errors in upper subsystems.

The structure of the simulated system is:

[[https://github.com/RCPRG-ros-pkg/velma_system/blob/master/doc/system.dot.png|alt=simulated system]]

The structure of the real-hardware system is similar:

[[https://github.com/RCPRG-ros-pkg/velma_system/blob/master/doc/system_hw.dot.png|alt=real-hardware system]]

The only difference between them is in the lowest level of abstraction.
Subsystems that communicate with hardware are exchangeable with one subsystem that simulates the whole robot.

## Behaviors
Each subsystem realizes one or multiple behaviors. The behavior switching is governed by a Finite State Machine (FSM), so that one behavior can be executed in one or multiple states.

### velma_core_ve_body
FSM of velma_core_ve_body subsystem:

[[https://github.com/RCPRG-ros-pkg/velma_system/blob/master/doc/velma_core_ve_body_fsm.png|alt=FSM of velma_core_ve_body subsystem]]

The conditions are:
* &#963;_0 = recvStatus and ((not rLwrOk) or (not lLwrOk) or (not rLwrInCmdState) or (not lLwrInCmdState) or (not tMotorOk) or (not hpMotorOk) or (not htMotorOk))
* &#963;_1 = recvStatus and rLwrOk and lLwrOk and rLwrInCmdState and lLwrInCmdState and tMotorOk and hpMotorOk and htMotorOk
* &#963;_2 = (not recvStatus)
* &#963;_3 = TRUE
* &#963;_4 = (not recvCommand) or (not rLwrCmdOk) or (not lLwrCmdOk) or (not tCmdOk) or (not cmdExitSafeState) or (not safeIterationsPassed500)
* &#963;_5 = recvCommand and rLwrCmdOk and lLwrCmdOk and tCmdOk and cmdExitSafeState and safeIterationsPassed500
* &#963;_6 = recvStatus and ((not rLwrOk) or (not lLwrOk) or (not rLwrInCmdState) or (not lLwrInCmdState) or (not tMotorOk) or (not hpMotorOk) or (not htMotorOk))
* &#963;_7 = recvStatus and rLwrOk and lLwrOk and rLwrInCmdState and lLwrInCmdState and tMotorOk and hpMotorOk and htMotorOk
* &#963;_8 = (not recvStatus)
* &#963;_9 = recvCommand and rLwrCmdOk and lLwrCmdOk and tCmdOk
* &#963;_10 = (not recvCommand) or (not rLwrCmdOk) or (not lLwrCmdOk) or (not tCmdOk)
* &#963;_11 = recvStatus

### velma_core_cs

FSM of velma_core_cs subsystem:

[[https://github.com/RCPRG-ros-pkg/velma_system/blob/master/doc/velma_core_cs_fsm.png|alt=FSM of velma_core_cs subsystem]]

The conditions are:
* &#963;_0 = veBodyStatusValid and (not veBodyInSafeState)
* &#963;_1 = IN_ERROR
* &#963;_2 = (not IN_ERROR) and recvOneCmd and recvCartImpCmd
* &#963;_3 = (not IN_ERROR) and recvOneCmd and recvJntImpCmd
* &#963;_4 = (not IN_ERROR) and recvOneCmd and recvSafeColCmd
* &#963;_5 = IN_ERROR
* &#963;_6 = (not IN_ERROR) and recvOneCmd and recvCartImpCmd
* &#963;_7 = (not IN_ERROR) and recvOneCmd and recvJntImpCmd
* &#963;_8 = IN_ERROR
* &#963;_9 = (not IN_ERROR) and (not recvOneCmd)
* &#963;_10 = (not IN_ERROR) and recvOneCmd and recvJntImpCmd
* &#963;_11 = (not IN_ERROR) and recvOneCmd and recvSafeColCmd
* &#963;_12 = IN_ERROR
* &#963;_13 = (not IN_ERROR) and (not recvOneCmd)
* &#963;_14 = (not IN_ERROR) and recvOneCmd and recvCartImpCmd
* &#963;_15 = (not IN_ERROR) and recvOneCmd and recvSafeColCmd
