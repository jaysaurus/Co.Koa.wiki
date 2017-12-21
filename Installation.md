(This document is pending NPM release, probably late December 2017/early January 2018.  These instructions will not work at this juncture)
**Note** Co.Koa has only been tested with Linux environments.  Support for other OS environments is purely speculative.

To install a local instance of Co.Koa, you will need to install the co-koa-cli from the NPM repository.  If you do not as yet have NPM and/or NodeJS installed, please visit: https://www.npmjs.com/ and follow the relevant instructions.

1. To install co-koa-cli, enter `npm i co-koa-cli -g` into your terminal

2. Create a directory where you would like your Co.Koa instance to live and ensure you have permission to read, write and execute within it.

3. In terminal, navigate to your project's directory folder and type co-koa-cli --create

4. the interface will request an NPM-friendly name for your project (npm advises names in lower case with no special characters), a repository URI and an "author" name. You can leave these names blank for now if you like, they merely update the respective fields in the project's package.json (which can be altered at a later time)

5. Now type `npm i` to install Co.Koa's dependencies.

6. Your project is installed! You'll need to wire it up with a mongoose database to finish things off.  Visit https://www.mongodb.com/ for instructions.

7. in you project, navigate to `\config\config.json` and set the MongoDB_URI accordingly (most likely, the default config URI will work while testing things out on a local machine).

8. You're ready to go!