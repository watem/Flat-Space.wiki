# System generation
When a new star system is generated, first the star(s) are selected, then planets in their orbits, and then moons around the planets. After this, asteroids and other no mass objects are filled in.

### Eligible Central Objects
The following objects can be selected as the basis of a star system, objects in parentheses are not planned in initial versions.
* Any Star
* Black Holes
* Brown Dwarves
* (Gas clouds) (Nebulae systems: these do not contain any mass objects but have large amounts of gas clouds)

## Placing New Objects:
If the parent is a binary barycenter, then the two children's masses are compared to select their distance from the barycenter. Additionally the two children should have masses with similar orders of magnitude.

For all other objects, the new child object must be placed within the parent's [Hill Sphere](https://en.wikipedia.org/wiki/Hill_sphere). Additionally the child object should be significantly less massive to not upset the parent-child relationship.
Children can also be placed at distances with [Orbital Resonance](https://en.wikipedia.org/wiki/Orbital_resonance), especially [Laplace Resonance](https://en.wikipedia.org/wiki/Orbital_resonance#Laplace_resonance), alternatively they can also be ejected from these regions of resonance: [See the "destabilize" paragraph](https://en.wikipedia.org/wiki/Orbital_resonance#Types_of_resonance).




# Planetary Features
After all of the orbital bodies have been placed, all bodies calculate their resources as well as any other features might be present such as native populations, ruins, and research anomalies. 