# Code-Layout

Currently, the repositories /src-tree contains at least the following components

## Storage-Backend
* storage/db.py contains custom, hand-build SQL queries to take care of storing our data
* however, there is also a good chunk of (almost non documented) logic hidden in between (prime example: `__solve_overlaps`)
* storage/storage.py provides some basic controler like functionality 
* Both rely in `hamster.lib.__init__.Fact()` for most of the fact-parsing that turns what we call 'raw_fact'-strings (fact-properies encoded in a specific string) into a Fact object. This seems to be one of the few instances we actually try to harness benefits of OOP


## dbus-service
* hamster-service.py / hamster/client.py
* hamster-service.py provides the 'dbus-server'
* entire API is undocumentend, Return values are inconsistent, now feedback/error reporing
* assumes PKs to be Int > 0
* client.py has some doc-strings
* service.py seems to prove
* seems to depend on gtk/gi for mainloop. Is that realy needed?

## CLI
* Mainly a cli-interfaces using the dbus-service client to issue its request to backend functionality.
* contains some doc-strings illuminating the API a bit.
* ! Implements its own 'raw_fact' parsing! In doing so it accepts date information which hamster-service does not.

## Hamster-GTK
* This is propably the biggest culprit to the messy state of the module. Parts or it are spread around most of the source-tree
* main entry point hamster.lib.preferences. From there Controler() seems to be in charge of managing the GTK bit whiles, RuntimeStorage functions as an interface to the dbus-client. 
* Main entry/start-point is not even clear, it almost seems that individual windows just inherit from Controler to create a ad-hoc session

# Versioning

As part of our efforts to transition to GTK3 we upgraded a new [major release](https://github.com/projecthamster/hamster/releases/tag/v2.0-rc1) version (2)