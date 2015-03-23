Just a few words about the project created by weeeBox.

This project is amazing, but you will need a fair amount of work to get a code that does not compile :)

But during the process, you will remove all the actionscript specific features (like getDefinitionByName, which cannot work in c++ or C#) and you'll end with all your class with the right name, in the right file, and a big part of your functions will be ok, saving a lot of work.

== Launching the project ==
Get the source from GitHub and compile FlexAscParser in Eclipse. I don't remember how I've done, some trial and error until it works, so I can't help you with that part

Then in eclipse, change the "Run configurations", "Arguments" section, and add:
*In first line, the destination directory
*In second line, your project directory

F11 will run the project and you should have quickly a crash or an exception

== updating your project ==
The first kind of problem will come from your own code, using nonconvertible feature from actionscript. It is better to remove them now, while you have a working actionscript project, than to have to rewrite them in a non working C# or c++ project you cannot even compile.

This is done by refactoring your code. For example, I've done for my project:
*Replacing getDefinitionByName by factories
*Correct a lot of warning/error that actionscript ignores, like returning a value in a void function
*Add some temporary variables when using Vector.< Vector.< > > as they are difficult to handle
*Using Dictionary instead of Object when possibles

== updating the converter project ==
The second kind of problem is unknown class or function. Not all the actionscript classes have been added, and not all the functions have been coded in those classes.

It is quiet easy to add a new class. Just have a look in bc-api/scr/bc/flash or bc-platform/src/bc/flash : there are a lot of actionscript classes in there. If one is missing, just add it and the conversion will continue. You can find more information on weeeBox tumblr: http://weeebox.tumblr.com/

== finalizing the conversion ==
In last resort, you'll have to comment some part of your code. I didn't succeed in convert RegExp for example.

Once all problems have been taken care of, you will have a lot of cpp / c# classes ready to not compile. You still have to replace converted flash api classes, but most of the work you've done in updating your project have already been tested, so it should not be that long.