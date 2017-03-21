The project is set up to automatically generate markdown files for your scripts' JSDoc, on save.

This requires [jsdco2md](https://github.com/jsdoc2md/jsdoc-to-markdown/wiki/How-to-use-with-npm-run) to be installed on your system, together with the [Atom "on-save" package](https://atom.io/packages/on-save).  
Once you have this installed, copy an existing command in `.on-save.json` to a new entry in the array, and specify the required file name in `files`.

You can customize the output file name if you desire. See the ["on-save" page](https://atom.io/packages/on-save) for variables you can use.

Once configured, `yourScript.md` will automatically be generated when you save `yourScript.js`.

