# The ko-script Roadmap 2021

At now(2021 February) our project has many problems to solve eagerly, such as code style lint problems and lack of testing.
We will focus on these problems in the first quarter.

It's has been about 4 months since webpack release [version 5](https://webpack.js.org/blog/2020-10-10-webpack-5-release/) in 2020.10.10, and it's time we should look into the future. 

In the second quarter, The main jobs of this repos is upgrade webpack to version 5 combine with it's ecosystem such as loaders and plugins.Also we should focus on migrate configs/features from dtstack and integer with it's requirements in the real word.

The third quarter is a quarter that making preparations for open source offically. Docs and examples will be supplied, and more testings will be added.Also we will optimize CI/CD process in this quarter.

The last quarter we will focus on fix bugs and enhance functions that from community. 

## Goals
* Make webpack use as eazy as possible
* Every feature's config must be configurable and flexable

## Details
The below lists will help you understand what we will do in the future.
### Q1:Rules & Research
- [x] Support eslint and prettier
- [x] Add github actions
- [x] Research if git hooks tools can be integrated in ko-script and it's cost
- [x] Research webpack 5 and it's new features, traps and advantages
### Q2:Integrate & Update
- [x] Upgrade webpack to version 5 combine with it's ecosystem
- [x] Migrate [ko-babel-app](https://github.com/dtux-kangaroo/ko-create-app/tree/master/packages/ko-babel-app) into ko-script(or not?)
- [x] Update ko-script's ecosystem,include ko scaffolds and so on
- [x] Integrated with dtstack project, fixed bugs
- [x] Use [esbuild](https://esbuild.github.io/) to speed up build process(choosable)
- [x] Unit test & sonar 
- [x] Support more funny features
### Q3: Simpler & Stronger
- [ ] React & Vue framework's specific plugins & loaders should be installed after choose
- [x] Remove some unnecessary features 
- [x] enhence performance: install, dev and build processes
- [x] More testing
- [x] Supply docs & examples
### Q4:Community
- [x] fixed bugs
- [x] enhencement