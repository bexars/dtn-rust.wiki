# DTN
* Public world wide dtn would be built as a hierarchical namespace with the current domain system built as one leg of the tree
** 
* Plan for future growth off-planet
** Moon
** Mars
** Asteroids
** Spaceships
* Plan for connecting to terrestial mobile assets such as planes, ships, trains, automobiles, humans
** Trains, autos and humans are more straightforward due to limited geographical range and land based
** Planes and ships should be able to be uniquely identified globally and be able to route efficiently where ever they are connected
** Planes move quickly between uplinks and can have intermittent connectivity
*** ATC/Ground OPS digital uplink
*** Plane - Plane communication
** Ships
*** Satellite or shore based connectivity

## Solar system wide naming
* Major gravitational bodies will be highest level for routing hierarchy
** earth, mars, luna.earth, eros.asteroid (maybe eros.belt instead), europa.jupiter
** asteroid belt is non-obvious how to do smart routing
** generally try to group nodes that are consistently within 1 light second of each other

## Integrate the existing domain hierarchy into a Sol wide naming system
* <domain name>.ip.<geographical bound>
** example.com.ip.earth ( All domains on the existing Internet would be referenced this way )
** mcmurdo.gov.ip.antarctica.earth ( Disconnected terrestial networks would be subbed )
** mail.spacex.com.ip.mars ( Use of IP networking will still be preferential for most communications )



# Node