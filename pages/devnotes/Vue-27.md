Vue 2.7 is the last Vue 2 release and will be supported until the end of 2023.  There some Vue 3 features that have been
backported to help prepare for a Vue 3 upgrade.  Two of the best articles on Vue 2.7 are:

https://blog.vuejs.org/posts/vue-2-7-naruto.html   
https://vuejs.org/guide/extras/composition-api-faq.html

This page discusses some of the steps done to investigate how an upgrade to Vue 2.7 could be done and what issues were
encountered when doing an upgrade.  The work is captured on the branch 'vue-27' in the appfactory repo.

## Vue CLI Upgrade
When starting the upgrade the current vue-cli was 3.0.3.  The upgrade installed 5.0.8.
```javascript
vue --version
3.0.3

npm install -g @vue/cli

vue --version
@vue/cli 5.0.8
```
A cursory test of the application UI was done.  The unit and E2E tests were then run successfully.  There were issues
running the appfactory unit tests which failed a number of times with a 'createDocumentFragment' error which is a 
time-out problem that does occur.  Repeating the failed tests and the full 'npm run test:unit' resulted in successes.
This is noted since there may be more of a problem with the time-outs under the newer version of Vue.
```javascript
TypeError: Cannot read property 'createDocumentFragment' of null
```

## Vue 2.7
The following steps were made while upgrading to Vue 2.7
* changed the vue dependency in package.json to ^2.7.0
* changed the vue-template-compiler in package.json to ^2.7.10  
__NOTE:__  The page 'Vue 2.7 "Naruto" Released' states that vue-template-compiler is no longer needed.  When it was
removed it caused a dependency error during startup, so it was restored and upgraded.
* delete package-lock.json
* removed node_modules directory structure
* ran 'npm install' to rebuild node_modules and upgrade dependencies

A cursory test of the application UI was done.  The unit and E2E tests were then run successfully.

## Node and Git Versions
As a part of the testing the Node and Git versions were upgraded and retested to see if there were any issues.  In the 
past there have been issues with Node versions and sequelize.

The following upgrades were done and tested:
* git version 2.37.3
* node version v16.17.1

Again the UI was tested to see if any issues appeared and none were found.  The unit and E2E tests were re-run
sucessfully.

