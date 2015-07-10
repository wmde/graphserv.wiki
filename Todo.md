* graphcare: implement 'long-running mode' in addition to cronjob-style execution -> https://phabricator.wikimedia.org/T105464
* graphcare: continuous updates -> https://phabricator.wikimedia.org/T105465
* graphcare: start from /etc/init.d? (something other than user cron) -> https://phabricator.wikimedia.org/T105467
* ~~graphcare: lockfile~~ Done
* ~~replace select loop with libevent~~ Done
* ~~cgstat web status app~~ [Done](http://tools.wmflabs.org/cgstat/)
* optimize so that continuous updates work with large wikis (check replace-* code in graphcore and gpfeeder script) -> https://phabricator.wikimedia.org/T105488
* hostmap: switch to lighttpd? -> https://phabricator.wikimedia.org/T105489
* switch to syslog (tbd) -> https://phabricator.wikimedia.org/T105490
* .deb packaging -> https://phabricator.wikimedia.org/T105491
* [[Puppetization]] -> https://phabricator.wikimedia.org/T105495
* document/improve makefile params -> https://phabricator.wikimedia.org/T105492
* update documentation: explain which wikis and namespaces are carried, how often data is updated, hostmap, etc -> https://phabricator.wikimedia.org/T105493
* ~~debug problem with 'hanging' cores. possible problem with libevent code?~~ [fixed](https://github.com/wmde/graphserv/commit/0311a6afc053915a5986d1b6ef5be12c47eae64b)
* catcycle ~~& cgstat(done)~~: move to separate labs tool, set link in catgraph tool description -> https://phabricator.wikimedia.org/T105494