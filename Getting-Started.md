I want to test-drive ApiGeek:Architect
======================================

ApiGeek:Architect is built using NodeJS. If you're new to node, pre-read [Getting Started](https://www.npmjs.com/package/ApiGeek-dialect/tutorial).

You install ApiGeek:Architect as a system-wide CLI command:

	$ npm install apigeek-architect -g

To run it simply type:

	$ apigeek

However, It won't do much else until we provide some feature scenarios.

By default, ApiGeek:Architect looks for ".feature" files recursively, starting in the current directory.

I want to create my first feature
=================================

1) To quickly create a few examples in the ./features folder, type:

		$ apigeek --example

This will create the ./features folder and copy some simple examples.

It will also write your default configuration to ./apigeek.json

It won't damage if you run it again, except re-save your ./apigeek.json config.

Or, you can just create the ./features folder and a default "apigeek.json" without the examples:

	$ apigeek --init

2) To execute your example ".feature" files, type:

		$ apigeek

I want to learn more about ApiGeek:Architect
============================================

For runtime options, type:

	$ apigeek  -h

We actively add capabilities and fix bugs. To upgrade to the latest version, type:

	$ npm update apigeek-architect -g

For more information, please read:

[Example Features](../tree/master/features/). 

[Basic Dialect](../tree/master/docs/vocab.md). 

[Advanced Dialect](../tree/master/docs/advanced.md). 

[Something Went Wrong](../tree/master/docs/errors.md). 

[Web API Dialect](https://github.com/apigeek/dialect-webapi/blob/master/vocab.md). 

[Web API Advanced](https://github.com/apigeek/dialect-webapi/blob/master/advanced.md). 

[Web Apps Dialect](https://github.com/apigeek/dialect-webapp/blob/master/vocab.md). 

[Web Apps Advanced](https://github.com/apigeek/dialect-webapp/blob/master/advanced.md). 

[Software Blueprint Dialect](https://github.com/apigeek/dialect-blueprint/blob/master/vocab.md). 

[Software Blueprint Advanced](https://github.com/apigeek/dialect-blueprint/blob/master/advanced.md). 
 