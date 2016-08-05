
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
12. run `typings install dt~node --global --save` - it will add nodejs to `typing.json`
13. copy index.html from quick start over
14. create `systemjs.config.js` file according to quick start
15. add `tsconfig.json` file according to quick start
16. create `app` folder
17. inside `app` folder, create `main.ts` file according to quick start
18. also create `app.component.ts` file according to quick start
19. run `npm start` to bring the app up

note: browser sync comes with lite server, default port is 3000

Hook ui project to original solution exchange:

1. Modify `.ignore` file in exchange solution - add the following 
    `src/ui/app/**/*.js`
    `src/ui/app/**/*.map`
    `src/ui/typings/`
2. Add `config.ts` file to configure base uri

