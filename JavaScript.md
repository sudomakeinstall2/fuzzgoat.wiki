To configure your JavaScript project for fuzzing you need a harness function that calls the function you want to fuzz. Here is the outline of a harness function:

```js
function fuzz(buf) {
  // call your package with buf  
}
module.exports = {
    fuzz
};
```

The fuzzer will call your function repeatedly and with new data in a loop. You should catch and ignore the expected exceptions that are thrown when you call your function with invalid input. For example:

```js
const myfunction = require('./index.js');

function fuzz(buff){
   try{
       myfunction(buff);
   } catch(e) {
     if (e instanceof MyException){}
     else {
       throw e;
     }
   }
}
```

For more information about the fuzzer and how to run the harness you can visit [jsfuzz](https://gitlab.com/gitlab-org/security-products/analyzers/fuzzers/jsfuzz) repository. The fuzzer we use is a modified version of jsfuzz.

After making sure your harness works as expected you should create a file named config in your repository.

```yaml
pathToExecutable: PATH_TO_THE_HARNESS_FILE.js
args: ""
lang: js
```

Here is an example of a harness fucntion for the [js-yaml](https://github.com/nodeca/js-yaml) library.

```js
const yaml = require('./index.js');

function fuzz(buff){
   try{
       var doc = yaml.load(buff);
   } catch(e) {
     if (e instanceof yaml.YAMLException){}
     else {
       throw e;
     }
   }
}

module.exports = {
   fuzz
};
```







