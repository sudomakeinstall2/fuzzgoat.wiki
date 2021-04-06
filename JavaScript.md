To configure your JavaScript project for fuzzing you need a target function that calls the function you want to fuzz. Here is the outline of a target function:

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

For more information about the fuzzer and how to run the target you can visit [jsfuzz](https://gitlab.com/gitlab-org/security-products/analyzers/fuzzers/jsfuzz) repository. The fuzzer we use is a modified version of jsfuzz.

After making sure your target works as expected you can create a project for it in https://redtest.ca/cyfuzz. Assuming you have saved the target function as `fuzz.js` and its located in the root directory of repository, the configuration of your project will look like this:

```yaml
target: fuzz.js
```

If you need to install dependecies for your package you can add `build` option to your configuration:

```yaml
target: fuzz.js
build:
  - npm install
```

Here is an example of a target fucntion for the [js-yaml](https://github.com/nodeca/js-yaml) library.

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

Here is an example of a target fucntion for the [xml-js](https://github.com/nodeca/xml-js) library.

```js
var convert = require('./index.js');

function fuzz(buff){
   try{
       var doc = convert.xml2json(buff, {compact: true, spaces: 4});
   } catch(e) {
     if (e.message.includes("Text data outside of root node") || 
         e.message.includes("Non-whitespace before first tag") ||
         e.message.includes("Invalid character in tag name") ||
         e.message.includes("Invalid attribute name")||
         e.message.includes("Invalid character in entity name")||
         e.message.includes("Attribute without value")||
         e.message.includes("Unencoded <")||
         e.message.includes("Unquoted attribute value")||
         e.message.includes("Invalid character entity")||
         e.message.includes("Converting circular structure to JSON")|| //this is a bug
         e.message.includes("No whitespace between attributes")||
         e.message.includes("Forward-slash in opening tag not followed by >")||
         e.message.includes("Invalid characters in closing tag")||
         e.message.includes("Invalid tagname in closing tag")||
         e.message.includes("Unmatched closing tag")||
         e.message.includes("Unexpected close tag")) {}
     else {
       throw e;
     }
   }
}

module.exports = {
   fuzz
};
```

The configuration for both of this projects will look like this:

```yaml
target: fuzz.js
build:
  - npm install
```




