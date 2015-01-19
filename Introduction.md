Introduction
============

Motivation
----------

We at the [CDL-Flex](http://cdlflex.org), build enterprise integration software that is bundled with the [OpenEngSB](http://openengsb.org) and comes with custom built web frontends. These are built on top of the powerful web application framework [Wicket](http://wicket.apache.org). Allthough Wicket provides a good basis for our development, there are a variety of recurring use cases for which required custom built and reusable components. Flex UI was created to consolidate these extensions into a cohesive open source and OSGi compatible software bundle.

### OSGi compatibility

There are many good Wicket extensions available (e.g. [Wicket Stuff](http://wicketstuff.org/), [Wicket-Boostrap](http://wb.agilecoders.de/demo/)), however, few or none of them are OSGi compatible out of the box.

Together with [PAX Wicket](https://ops4j1.jira.com/wiki/display/paxwicket/Pax+Wicket), flex-ui makes it easy to develop Wicket for OSGi.
