* graphcare: implement 'long-running mode' in addition to cronjob-style execution -> https://phabricator.wikimedia.org/T105464
* graphcare: continuous updates -> https://phabricator.wikimedia.org/T105465
* graphcare: start from /etc/init.d? (something other than user cron) -> https://phabricator.wikimedia.org/T105467
* ~~graphcare: lockfile~~ Done
* ~~replace select loop with libevent~~ Done
* ~~cgstat web status app~~ [Done](http://tools.wmflabs.org/cgstat/)
* optimize so that continuous updates work with large wikis (check replace-* code in graphcore and gpfeeder script)
* hostmap: switch to lighttpd?
* switch to syslog (tbd)
* .deb packaging
* [[Puppetization]]
* document/improve makefile params
* update documentation: explain which wikis and namespaces are carried, how often data is updated, hostmap, etc
* ~~debug problem with 'hanging' cores. possible problem with libevent code?~~ [fixed](https://github.com/wmde/graphserv/commit/0311a6afc053915a5986d1b6ef5be12c47eae64b)
* catcycle ~~& cgstat(done)~~: move to separate labs tool, set link in catgraph tool description