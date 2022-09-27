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


