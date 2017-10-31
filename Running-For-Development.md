Please make sure you've completed your [environment setup](Setup-Dev-Environment) before attempting to run the project.

For all `grunt` operations, cd into the scripts folder.

# Service Development

`grunt develop`

This will run the typescript linter and compiler, if all is good, then it will launch the server at `localhost:3000` and watch any .ts files for changes. Once they have changed, the typescript compiler and linter will run again and the server will reload with the changes. 

# CLI Development

TODO

# Capture/Replay independent development

TODO

----

# Grunt and MyCRT

Unlike other npm projects, MyCRT doesn't make use of npm's scripts feature. Since all of the modules are interdependent on each other, all development tasks are managed in a centralized location. This encourages use of a complete MyCRT environment. 

the use of grunt should be from within the `scripts` directory where `Gruntfile.js` has been configured for our environment. Grunt will take care of:

- TypeScript linting (with tslint)
- TypeScript compiling (with tsc)
- file watching (actions trigger automatically when files change) 
- server restarting (similarly, when a file changes)

This will make development a breeze. 

## TypeScript and TSLint Configuration
 
All modules that use TypeScript and TSLint have typescript and tslint as devDependencies, but grunt uses its own tsc compiler and tslinter, not the locally installed ones for each package. In order to make local package operations, grunt operations, and VSCode all agree on how linting and compiling happens, configuration is delegated to `scripts/tsconfig.json` and `scripts/tslint.json`. Local modules use symlinks to mirror those files, and `Gruntfile.js` loads those configuration files to use for its tasks.

----
