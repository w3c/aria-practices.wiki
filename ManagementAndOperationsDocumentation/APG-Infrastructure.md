This page is an overview of the infrastructure used to maintain the health of this repository. 

# Github Apps

## Greenkeeper
The Greenkeeper app is enable on this repository to update npm dependencies. You can read about how it works in the [initial PR enabling Greenkeeper](https://github.com/w3c/aria-practices/pull/1103). In summary: if a npm dependency has a new release, then Greenkeeper will open a PR with the bump version number in [package.json](https://github.com/w3c/aria-practices/blob/master/package.json). This will trigger all tests to run. It's possible the version bump of a dependency will introduce a breaking change which will have to be investigated and fixed manually.

## Travis
Travis is used for continuous testing on this repository. Travis jobs are configured in [.travis.yaml](https://github.com/w3c/aria-practices/blob/master/.travis.yml).

## Preview Bot
[Preview bot](https://github.com/tobie/pr-preview) will produce a link to the new specification and a diff between the new and old specification on PRs that edit the spec. It then edits the PR description to add these links.

# NPM Modules

## ava

[AVA](https://github.com/avajs/ava) is a testing framework used to run regression tests of the example widgets in  the `examples/` directory, read more about our [testing framework here](https://github.com/w3c/aria-practices/wiki/Regression-Tests-for-APG-Example-Pages).

## cheerio

[Cheerio](https://github.com/cheeriojs/cheerio) is used to parse html by the [regression report](https://github.com/w3c/aria-practices/blob/master/test/util/report.js) and the [script](https://github.com/w3c/aria-practices/blob/master/scripts/reference-tables.js) that creates the examples/index.js file.

## cspell

[cspell](https://www.npmjs.com/package/cspell) is a spell checker which runs during `npm run lint`.

## eslint

[ESLint](https://eslint.org/) is a javascript linter which runs during `npm run lint`.

## geckodriver

Geckodriver is used to control firefox for the regression tests of the widgets in the `examples/` directory, read more about our [testing framework here](https://github.com/w3c/aria-practices/wiki/Regression-Tests-for-APG-Example-Pages).

## glob

[glob](https://www.npmjs.com/package/glob) is used in the [script](https://github.com/w3c/aria-practices/blob/master/scripts/reference-tables.js) that creates the examples/index.js file.

## husky

TO DO: What is this for?

## lint-staged

TO DO: What is this for?

## run-node

This is used by merge-driver.

## selenium-webdriver

Selenium Webdriver is our browser testing framework, read more about the [framework here](https://github.com/w3c/aria-practices/wiki/Regression-Tests-for-APG-Example-Pages).

## stylelint

CSS linter which runs during `npm run lint`.

## stylelint-config-standard

CSS linter which runs during `npm run lint`.

## vnu-jar

HTML linter which runs during `npm run lint`.

## [npm-merge-driver](https://www.npmjs.com/package/npm-merge-driver)

This utility will help us when Greenkeeper (see section on Github apps) has updated a dependency in `package.json` and creates a merge conflict in the auto-generated `package-lock.json` npm file. The merge conflict is automatically fixed by this utility.
