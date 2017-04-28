This tutorial covers basics of developing a juju charm with a base layer.

A base layer is a charm that holds some common functionality, perhaps some package installations you always use
or deploys code which is common to all your applications across many different charms you develop.

The layer hello-world-layer will check that a file /etc/motd exists and if it does, add a row in it.

All files and code in this tutorial can be found here: https://github.com/erik78se/juju

Make sure to complete the "hello-world" tutorial before starting this one.