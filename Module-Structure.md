In order to keep all developer operations in the scripts directory, the structure of our npm modules must follow a uniform convention. This page will explain the roles and relationships between our npm modules, as well as the common structure of each.

# Modules

Each module lives in a directory within the root of the repository and has the npm namespace `@lbt-mycrt/MODULE` 

<dl>
<dt>scripts</dt><dd>Developer scripts and tools. Not technically part of the MyCRT code.</dd>
<dt>common</dt><dd>Common functionality for other modules.</dd>
<dt>capture</dt><dd>The stand-alone capture module. This is a program that will collect the capture file from a database.</dd>
<dt>replay</dt><dd>The stand-alone replay module. This is a program that will perform replays from capture files.</dd>
<dt>gui</dt><dd>The website front-end.</dd>
<dt>service</dt><dd>The express service that the MyCRT solution is built around.</dd>
<dt>cli</dt><dd>a cli client that accesses the service.</dd>
</dl>

# Module Structure

All modules follow this directory structure.

```
MODULE
|-- dist
|   |
|   |-- test
|   |   |
|   |   |-- *.test.d.ts
|   |   |-- *.test.js
|   |   |-- *.test.js.map
|   |
|   |-- *.d.ts
|   |-- *.js
|   |-- *.js.map
|
|-- node_modules
|
|-- src
|   |
|   |-- test
|   |   |
|   |   |-- *.test.ts
|   |
|   |-- *.ts
|
|-- package-lock.json
|-- package.json
|-- README.md
|-- tsconfig.json -> scripts/tsconfig.json
|-- tslint.json   -> scripts/tslint.json
```