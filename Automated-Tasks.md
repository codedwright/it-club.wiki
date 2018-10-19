# After making changes:
-  Watch for file saves with `grunt watch` 
    - Concatenates JavaScript and runs Compass for Sass preprocessing  
- `grunt concat` concatenates JavaScript into portfolio.js and scripts.js
- `grunt compass` preprocesses Sass and .scss files into styles.css
1. After changes are made and files are saved stage changes to git
2. Write commit message according to [Angular Commit Message Conventions](https://github.com/angular/angular.js/blob/master/DEVELOPERS.md#-git-commit-guidelines)
3. Enforce [semantic versioning](https://docs.npmjs.com/getting-started/semantic-versioning) with: `grunt bump:patch`, `grunt bump:minor`, `grunt bump:major` 
4. Deploy with `grunt deploy`

Table Of Contents
=================
* [Setup](Setup)
* [Automated Tasks](Automated-Tasks)
* [Commit Convention](Commit-Convention)
* [Storyboard](Storyboard)
* [Reading Materials](Reading-Materials)
* [Products](Products)