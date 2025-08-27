# Exit Trap
## Energy Requirement
`energyRequirement`: How much RF per tick must be piped into the ports of the exit trap for it to function.  If this value is 0, then the exit trap will not require energy to work.  If it is positive, then each exit trap port must  receive the required amount of RF per tick in order to maintain the exit trap and trap an exit.

**Note:** The exit trap will consume 4x this energy requirement as it has four ports.

# Starting
## Start in Dimension
`startInDimension`: If this is true, then players will spawn in SCP 3008-1 and must successfully trap an exit and escape to access other dimensions.  If this is true, then players will also respawn in SCP 3008-1 until they successfully escape for the first time.

# Data
## Room Size
`roomSize`: This value controls the room size.  It should not be touched unless overriding the store generation.