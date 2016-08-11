
1. create a new folder for ui that is using angular2 inside exchange solution `src` folder
2. `npm init` - this will create package.json
3. click enter through the questions
4. open code (run `code .`)modify `package.json` according to angular quick start doc to add dependencies and devDependencies
5. run `npm install` after update package.json file (ignore warning) - it creates node_modules
6. create first file `index.html`
7. modify `package.json`, replace script section with quick start script section - it include typings
8. run `npm install`
9. run `typings init` - it creates `typing.json`
10. run `typings install dt~core-js --global --save` - it will add core-js to `typing.json`
11. run `typings install dt~jasmine --global --save` - it will add jasmine to `typing.json` (for testing)
12. run `typings install dt~node --global --save` - it will add nodeJs to `typing.json`
13. copy `index.html` from quick start on angular 2 site
14. create `systemjs.config.js` file according to quick start
15. add `tsconfig.json` file according to quick start
16. create `app` folder
17. inside `app` folder, create `main.ts` file according to quick start
18. also create `app.component.ts` file according to quick start
19. run `npm start` to bring the app up

note: browser sync comes with lite server, default port is 3000 if it runs from VS 2015 using IIS Express, if it runs from command line using 'dotnet run`, default port will be 5000.

Hook ui project to original solution exchange:

1. Modify `.ignore` file in exchange solution - add the following 
    `src/ui/app/**/*.js`
    `src/ui/app/**/*.map`
    `src/ui/typings/`
2. Add `config.ts` file in `exchange/src/ui/app` folder to configure base uri. For development, base uri should pointing to `localhost:3000` or `localhost:5000`, depends on how you serve the api project.
    `export const BASE_URI: string = "http://localhost:5000";`
    The following commit is doing this job: 
    https://github.com/sifeij/exchange/commit/f6c0816f75cb40c01d16dfba59591e77d572f9fa
3. **Cross-origin resource sharing**
    Following the steps below to make `api` project to be used for `ui` project service calls
    a. in folder `src/api/project.json` add: 
    `"Microsoft.AspNetCore.Cors": "1.0.0",`
    b. in file `src/api/Startup.cs`, add the reference to Cors and implement it in `ConfigureServices` method and `Configure method`:
    <img width="993" alt="screen shot 2016-08-06 at 7 31 49 am" src="https://cloud.githubusercontent.com/assets/2364337/17457239/f2a43fb6-5ba7-11e6-8eb6-be16f8f2a02f.png">
    c. reference base uri in ui service.
    The following commit is doing the job above:
    https://github.com/sifeij/exchange/commit/230f10feff7c050185c37487e8dcdb3c79c7f4f4#diff-eeae75ff3e294593650a13cabc96c26c
4. add bootstrap in `styles.css` and calling service from a component:
    `@import "node_modules/bootstrap/dist/css/bootstrap.css"`
    The following commit is doing the job above:
    https://github.com/sifeij/exchange/commit/8127b30458174e5be26d913bb7a0a33f41fe2d22
5. to use bootstrap collapsible navbar, we need to install jquery:
    a. run `typings install dt~jquery --global --save` - it will add jquery to `typing.json`
    b. add `jquery.min.js` and `bootstrap.min.js` script files in `index.html` page

    


