## Fast Orbital Mechanics Approximations
Barnes-Hut algorithm

## Planets
For simplicity's sake (and to save your CPU), most objects are initially created in a stable orbit, meaning there is no need to have to calculate the new positions at every time step. Doing it this way also reduces the inaccuracies inherent in the approximation technique. It won't take into account planetary wobble, but it's a fairly insignificant change. A future update may also allow for elliptical orbits.
In future, there may be a new class of asteroids that specifically orbit Lagrange points and will likely use the approximations. In addition there are plans to include comets whose paths will be approximated
## Ships
Real space is 3d, and so it follows 3d rules. Due to physics however, almost everything in the solar system is on a near 2d plane, and so the game simplifies everything by remaining on that plane, by the physics is still 3d. Unless a ship is counted as being landed, it has it's gravitational acceleration approximated. First the gravity from the stars and the planets and dwarf planets is calculated. Then if the largest acceleration isn't from a star, it also calculates the gravity from any satellites of the planet, and continue until the largest source is the same as the previous step. Comets and asteroids are too small to significantly affect your ships. <br/>
In a binary system, it can be difficult to tell if you're orbiting around one of the bodies or both. Most of your acceleration may be from one of the bodies, but that may be because one of the bodies is more massive than the other, and you're still orbiting the entire binary system as a whole. It is however impossible to be orbiting the lower gravitational effect though, so it will calculate which body has the larger pull, then calculate the effects of any satellites of that body, as well as the effects of the satellites of the binary system.

System --> Primary body + sub-bodies --> determine largest effect --> sub-bodies --> determine largest effect --> repeat

## Civilian Ships
To save on processing and the tedium of countless vastly different flight paths that could be interrupted by a planet passing through the middle of, you will not need to plan flight paths for civilian ships. Instead, civilian shipping will be assigned to a route and simply calculate the required delta-v and estimated time to perform a transfer. 
Military versions of civilian ships can be made at the cost of increased maintenance if you want them to supply your military fleet, or if you want to take a faster route or more efficient route that makes use of gravity assists.