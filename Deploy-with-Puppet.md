To get started you need a RPM package of event store. You can [build one](https://github.com/haf/fpm-recipes/tree/master/eventstore) on CentOS.

Once you have your package, you need to have a puppet module for automating the deployment. [Here's one](https://github.com/haf/puppet-eventstore) - it will ensure the package you just created is installed and allow you to give parameters to EventStore.

The module has a dependency on [supervisor](https://github.com/haf/puppet-supervisor) which is used to run the server. The RPM has a dependency on a [mono](https://github.com/haf/fpm-recipes/tree/master/mono) package.