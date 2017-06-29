## Getting started
Make sure you have `node` and `meteor` installed, check out the github repo, run `./initial_setup.sh`, go to `./frog`, and run `meteor`. 

## Repository structure
The repository is fairly complex, but we try to supply a number of tools to make it easier to work with. 

The main FROG program is in ./frog, and is a Meteor package. It is run by typing `meteor` once in that directory. This starts the meteor development server, which watches all files (including symlinked node modules) and automatically reloads on change. It includes Babel and all other build-steps that would otherwise be done by Webpack, etc. Because of Meteor, you should not use `yarn` to install the packages in ./frog, but `meteor npm install`. (Done automatically by `initial_setup.sh`).

All activities are independent npm packages, and are found in the `./ac` directory. Their directory names and package ids should be prefixed with `ac-`. They should all correspond to the `ActivityPackageT` type definition.

All operators are independent npm packages, and are found in the `./op` directory. Their directory names and package ids should be prefixed with `op-`. All operators should correspond to either the `productOperatorT` or `socialOperatorT` type definitions. 

`frog-utils` contains shared type definitions and useful functions. It is the only package that is available to all other packages (both ./frog, and ./ac/*, ./op/*), so any functionality shared between multiple packages should be placed there.

## Adding a new operator/activity
When adding a new operator/activity, there are a few steps to be taken. Key manual steps:

- copy an existing ac/op (easiest)
- change at least the name in the `package.json`, as well as the `id` in the `src/index.js` file
- `yarn` to install dependencies
- `npm run build` to build `./dist` files (`npm run watch` to watch and build continually)
- add the package to `./frog/package.json` (version: '*')
- add the package to either `/.frog/imports/activityTypes.js` or `./frog/imports/operatorTypes.js` (import it, and add it to the array)

This is all you need to do if you are planning to run `initial_setup.sh` again. (If you have already run `./initial_setup.sh`, you should do a `git clean -fdx` from the root directory first). If not, you need to also:

- symlink all the packages, including `.bin`, from the root `node_modules` to the new package `node_modules`
- symlink `./frog-utils` to the new package `node_modules`
- symlink the new package to `./frog/node_modules`

