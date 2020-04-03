# DTN
* Public world wide dtn would be built as a hierarchical namespace with the current domain system built as one leg of the tree
** 
* Plan for future growth off-planet
    * Moon
    * Mars
    * Asteroids
    * Spaceships
* Plan for connecting to terrestial mobile assets such as planes, ships, trains, automobiles, humans
    * Trains, autos and humans are more straightforward due to limited geographical range and land based
    * Planes and ships should be able to be uniquely identified globally and be able to route efficiently where ever they are connected
    * Planes move quickly between uplinks and can have intermittent connectivity
        - ATC/Ground OPS digital uplink
        - Plane - Plane communication
    * Ships
        * Satellite or shore based connectivity

## Solar system wide naming
* Major gravitational bodies will be highest level for routing hierarchy
   * earth, mars, luna.earth, eros.asteroid (maybe eros.belt instead), europa.jupiter
   * asteroid belt is non-obvious how to do smart routing
   * generally try to group nodes that are consistently within 1 light second of each other

## Mobile terrestial assets
* Planes
    * air.earth  
    * Tail numbers and flight numbers should be node identifiers
        * n201aa.reg.air.earth and aa123.sign.air.earth should refer to the same plane when it's flying a route
        * .reg. (tail registration - permanent)  .sign.  ( call sign or flight number - transient)
        * Opportunistic node names should be geographically applied
             * aa123.sign.jp.air.earth when in Japanese air traffic control 
        * American Airlines may also set up aa123.sign.aa.com.ip.earth
* Ocean going vessels
    * sea.earth
        * titanic.sea.earth 
             * Use international ship registry for unique naming
             * Opportunistically titanic.sea.uk.earth when along the coast
* Opportunistic geographical node names should be selected by information in routing protocols.  Picking an allowed name from the closest routes, especially ones attached to the next-hop

## Integrate the existing domain hierarchy into a Sol wide naming system
* <domain name>.ip.<geographical bound>
    * .ip is not currently a TLD so there is no conflict with existing domains
        * As of 02-Apr-2020 <https://data.iana.org/TLD/tlds-alpha-by-domain.txt> 
    * example.com.ip.earth ( All domains on the existing Internet would be referenced this way )
    * mcmurdo.gov.ip.antarctica.earth ( Disconnected terrestial networks would be subbed )
    * mail.spacex.com.ip.mars ( Use of IP networking will still be preferential for most communications )
* Would be referenced by SRV records 
    *      _tcpcl._tcp.example.com IN SRV 0 5 4556 dtn.example.com.
    * Off-planet, or disconnected nodes would have a route to ip.earth. that gets them to an Internet connected node
    * Internet connected nodes would have a DnsRoute entry for ip.earth. that would identify next-hop from DNS
    * Nodes can override this routing with more specific routes
    * More specific sub-domain nodes would be routed through the first parent with an SRV record
        * office.us.example.com.ip.earth would look up SRV records for office.tx.us.example.com, then us.example.com, then example.com

# Node
The node namespace is everything after the node identifier  dtn://example.com/node_namespace_here
* Top level should be reserved and not easily assigned by the Application Agent
    * Similar to port <1024 on POSIX systems
* Common bundle services should be top level names
    * echo, mail, time
* Users should have a namespace of their own similar to the /home directory
    * /user/\<username\> and /user/\<user ID\> should be reserved for whatever listeners an authenticated user wishes to run
        * Both namespaces should be available to each user 
    * Applications triggered by bundles to these names should run with the credentials of those users
        * Security considerations or straight lockout of /user/root and /user/Administrator should be considered
* Services bound to a name should also receive all subdirectories of those same names
    * A /mail registration should also receive /mail/jack and /mail/jill to allow building services that can relatively easily connected to
        * With this kind of setup.  A simple dtn bundle with sender eid of dtn://example.com.ip.earth/mail/alice recipient eid of dtn://spacex.com.ip.mars/mail/bob and a payload of UTF-8 "Subject: Howdy Martian\\n\\nHow are the hydroponics doing?\n -Alice" should be delivered directly to a standard email inbox with that simple message as the subject and body



     
