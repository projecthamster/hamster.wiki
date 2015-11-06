One of the most requested features (and the one that got me involved) is to find a solution to use hamster in a setting of multiple hamsters clients and/or even ob multiple devices that may not be desktops.

# The bad news
There is currently no support for that. Contemporary hamster, at the end of the day, uses hand written sql to write to a sqlite database. Most of this logic is found in src/hamster/storage.
There is no feasable way to change that. Even if one would go about changing the SQL-storing class, due to insuffient incapsulation this would most certainly break code that interacts with it.

# The good news
Major efforts are under way to change the entire hamster backend. As a result we hope to come up with a nicely compartmentalized package that in general allows for plugable storage-modules. As Part of this rewrite we introduce a SQLAlchemy based storage backend, which will allow us to use a huge variety of (potentially remote) databases to store our data.
This may not be enough for most of our desired use cases, as most databases may allow only one connection at a time.
BUT: once we got that far, the idea is to add another storage-backend that instead of using a database directly interacts with a given REST-Interface. If we get this far, we would be able to effectivly feed all our data to any timetracking service with a REST-interface (given its semantics are not entirely astranged from ours). Whilst most commercial providers may not allow us to do so there are plenty of rather mature FLOSS solutions out there. The django community alone has a couple of viable candidates.

Punshline: we hope to get there, but it will be a while. We are on our way, and are gratefull for anyone pitchcing in along the way! :)
