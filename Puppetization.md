* graphserv, graphcore, [graphcare](https://github.com/wmde/graphcare) all run as user catgraph.catgraph
* graphcare is triggered as an hourly user cronjob of catgraph.catgraph. graphcare ensures graphserv is running, reads configuration files, ensures graphcore processes are running, reads metadata from graphcores, refreshes category data from SQL replica if necessary. (may be changed to continous updates at some point. also, a graphcare run should be triggered immediately after a reboot.)
* graphcare also updates files in directory ~/hostmap with a mapping of all known graphs to the hostname they run on.
* sylvester.wmflabs.org [presents the hostmap over http](http://sylvester.wmflabs.org/hostmap/)
* currently apache is used for this, but i'd like to switch to lighttpd
* ports need to be opened/forwarded: 6666 and 8090 for every host with a graphserv instance, additionally port 80 for the hostmap server
* currently, the hostmap server is accessible from the "outside" of labs with an external ip address, but this may not be necessary because tools run on the labs infrastructure anyway. useful for testing though.

* According to [Puppet coding](https://wikitech.wikimedia.org/wiki/Puppet_coding#When_we_use_puppet), stuff should not be directly deployed from git. Should [Graphserv and Graphcore](https://github.com/wmde/graphserv/) be deb-packaged? PPA-style?

So, probably 2 roles:
* catgraph-worker (has graphserv & graphcore processes, updater script)
* catgraph-hostmap (presents graphname-to-host mapping)

Or 3 roles with an additional role "catgraph-base" which installs/configures the prerequistes for both (required apt stuff, etc)

In the current setup, all hosts need a shared /home directory which is enabled in Labs by default.