# StewPre2
The stew current build!
### Useful Fast Forwards: [The Config File](https://github.com/Big-Meli/Stew/wiki/StewPre2/_edit#the-config-file), [Built-in Variables](https://github.com/Big-Meli/Stew/wiki/%24_stewpre2/_edit#built-in-variables)
***

### The Config File

To begin with, let's talk about the config file! The config file is not necessary to run Stew because all the possible options that you can edit are in fact already in stew's code! But stew is meant to be able to be used by non-programmers and so you can set aliases for 'keywords' that are references when _stirring_ your stew (as opposed to _boiling_ your stew, where you can set aliases in the code that adhere to procedural coding)!

An example of the config file!:

````
.message as say
.create as declare
.string as text
````

Now let's take `.message as say` as an example and explain what each bit does
* `.message`: This is the `.message` option, it is the keyword that is typed in your stew code for when you want the console to type something.
* `as`: This is the part which allows us to set it to the value, without this part on a line which isn't commented or a whitespace, you won't be able to load the config file without an error!
* `say`: This is what you want the stew code to check for when you write it in your own stew!
* So we these all, we can make a 3-part description: The first argument is the option we are wanting to change, the second arguments specifies that what follows will be the value you wish to change it to, the last **argument is what the lias will be for when we type it in

### Built-in Variables