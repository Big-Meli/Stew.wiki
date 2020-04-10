## Welcome to stew! this programming language is brand new and barely functional but it's custom made and a work in progress! This programming language uses python as a gateway interpreter to convert simplistic procedural programming in to more complex procedural programming!
***
## The following is an early example of some stew code:
````yaml
message "The one you are looking for is me"
set string batmanidentity to Bruce Wayne
message "The Batman's identity is $batmanidentity"

//New Topic

message "STEW >>"
set string batmanspartner to log
message "Batman's AKA $batmanidentity new partner is said to be $batmanspartner by an unknown source"

//New Topic

message "x10 MULTIPLIER"
set int anynumber to log
set int newanynumber to calculate anynumber * 10
message "$anynumber multiplied by 10 is $newanynumber"
````
***
## Keywords
* ### [`message`](https://github.com/Big-Meli/Projects/wiki/stew#message-1)
* ### [`set`](https://github.com/Big-Meli/Projects/wiki/stew#set-1)
* ### [`wait`](https://github.com/Big-Meli/Projects/wiki/stew#wait-1)
These keywords allow you do special things within the code with the interpreter being a gateway between converting the stew code in to normal programming code! These keywords are used procedurally. That means that it goes one after the other. It's like time for example. If you need a password to enter a door but you don't know the password yet, how could you get through the door? That's right, you can't! Now to put it in to perspective, if you want to use a variable, how can you use it before it is made? Once again, you're right, you can't!
For example:
````yaml
1. We are going to set this to this
//This line is the first line so it's read first

2. We are going to set that to that
//This line is the second line and so it's the next to be read

3. We are going to do this with that and that
//Because this line is last, it's read last
````
For example:
````yaml
set string thisstring to "a string of characters" 
//This sets a string variable called thisstring to "a string of characters", first line, read first

set string yourname to log 
//This sets a string variable called yourname to what the logged input is , second line, next to be read

message "$yourname says >> $thisstring" 
//This prints a message with the placeholders being substituted for variable values, last line, last to be read
````
And using the latter example, we can infer that the last line, if `thisstring` is set to `"a string of characters"` and `"yourname"` is set to, for example `"John Doe"`, this:
````yaml
message "$yourname says >> $thisstring"
````
would be the same as writing this:
````yaml
message "John Doe says >> a string of characters"
````
***
### `message`
***
### `set`
***
### `wait`
***