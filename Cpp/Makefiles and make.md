Not sure why I'm adding makefiles under the `Cpp` section, maybe its because mostly C/C++ projects use makefiles.

Source: https://makefiletutorial.com/, https://swarnakar-ani24.medium.com/a-noobs-guide-to-using-make-and-writing-makefile-f718135d816b, https://academicweb.nd.edu/~zxu2/acms60212-40212/Makefile.pdf?utm_campaign=redirect&utm_medium=web&utm_source=www3.nd.edu

## `make`
 
 The `make` utility is a software tool for managing and maintaining computer programs consisting many component files. It automatically determines which pieces of a large program need to be recompiled, and issues commands to recompile them.

`make` reads its instruction from `Makefile` (called the descriptor file) by default.

-> Makefiles are used to help decide which parts of a large program need to be recompiled.

-> Makefile has a set of rules to determine which parts of a program need to be recompiled, and issues command to recompile them.

-> Makefile is a way of automating software building procedure and other
complex tasks with dependencies.

-> Makefile contains: **dependency rules, macros and suffix(or implicit) rules.**


## Makefiles

Here's an example dependency graph that you might build with Make. If any file's dependencies changes, then the file will get recompiled:

![](../assets/Pasted%20image%2020270101115625.png)


Makefile consists of “rules” that has a definite structure.  

Let’s see what a rule looks like:
```
target : prerequisites  
<TAB>recipe
```

**_target_** is usually the name of executable or object files. It can also be the name of an action such as clean.

**_prerequisite_** is a file name that is used as an input for ***target***. ***target*** could depend on multiple files which are separated by space. Some rules may not require prerequisites though.

**_recipe_** is a command that `make` executes. It may have more than one command either in the same line or each on its line.

Or, simpler:
```
# the following is 1 rule

targets: prerequisites
	command
	command
	command
```

The _targets_ are file names, separated by spaces. Typically, there is only one per rule.

Basically, the _commands_ are a series of steps typically used to make the target(s). These _need to start with a tab character_, not spaces.

The _prerequisites_ are also file names, separated by spaces. These files need to exist before the commands for the target are run. These are also called _dependencies_.


**A rule is preceded by a `<TAB>` character. If you prefer any other character other than tab, you can set the `.RECIPEPREFIX` variable to an alternate character.**


Other important points:

-> Lines beginning with a hash (**#**) are comments and are ignored.
-> Variables are in **ALL_CAPS** followed by a **=** sign. Its best practice to place all variables at the top of the file.
-> To use variable later in the file use `$(VARIABLE_NAME)` or `${VARIABLE NAME}`. The parenthesis/brackets are mandatory.
-> Starting the recipe with `@` will not print the command on terminal.

Simple makefile:

```
NAME = romit
test : 
	@echo $(NAME)
	@echo $(CXX)
```

Makefiles **must** be indented using TABs and not spaces or `make` will fail.


Run this command in the same directory as the makefile:

```bash
make
```

Output:

```
❯ make
romit
g++
```


Example 2:
```
hello:
	echo "Hello, World"
	echo "This line will print if the file hello does not exist."
```

- We have one _target_ called `hello`
- This target has two _commands_
- This target has no _prerequisites_

Run `make hello`. As long as the `hello` file does not exist, the commands will run. If `hello` does exist, no commands will run. 

Typically, when a target is run (ie, when the commands of a target are run), the commands will create a file with the same name as the target. Note that a file called `hello` is not created in this case.


Example 3:

Let's create a more typical Makefile - one that compiles a single C file. But before we do, make a file called `blah.c` that has the following contents:

```c
// blah.c
int main() { return 0; }
```

Then create the Makefile:

```
blah:
	cc blah.c -o blah
```

Run `make`. 

-> Since there's no target supplied as an argument to the `make` command, the first target is run. In this case, there's only one target (`blah`). The first time you run this, `blah` will be created. 

-> The second time, you'll see `make: 'blah' is up to date`. That's because the `blah` file already exists. 

But there's a problem: if we modify `blah.c` and then run `make`, **nothing gets 
recompiled**.

We solve this by adding a prerequisite:

```
blah: blah.c
	cc blah.c -o blah
```

When we run `make` again, the following set of steps happens:

- The first target is selected, because the first target is the default target
- This has a prerequisite of `blah.c`
- Make decides if it should run the `blah` target. **It will only run if `blah` doesn't exist, or `blah.c` is _newer than_ `blah`**

This last step is critical, and is the **essence of make**. What it's attempting to do is decide if the prerequisites of `blah` have changed since `blah` was last compiled. That is, if `blah.c` is modified, running `make` should recompile the file. And conversely, if `blah.c` has not changed, then it should not be recompiled.

To make this happen, it uses the filesystem timestamps as a proxy to determine if something has changed. This is a reasonable heuristic, because file timestamps typically will only change if the files are modified. 

But it's important to realize that this isn't always the case. You could, for example, modify a file, and then change the modified timestamp of that file to something old. If you did, Make would incorrectly guess that the file hadn't changed and thus could be ignored!


Example 4:

```makefile
blah: blah.o
	cc blah.o -o blah # Runs third

blah.o: blah.c
	cc -c blah.c -o blah.o # Runs second

blah.c:
	echo "int main() { return 0; }" > blah.c # Runs first
```

- Make selects the target `blah`, because the first target is the default target
- `blah` requires `blah.o`, so make searches for the `blah.o` target
- `blah.o` requires `blah.c`, so make searches for the `blah.c` target
- `blah.c` has no dependencies, so the `echo` command is run
- The `cc -c` command is then run, because all of the `blah.o` dependencies are finished
- The top `cc` command is run, because all the `blah` dependencies are finished
- That's it: `blah` is a compiled c program


If you delete `blah.c`, all three targets will be rerun. If you edit it (and thus change the timestamp to newer than `blah.o`), the first two targets will run. If you run `touch blah.o` (and thus change the timestamp to newer than `blah`), then only the first target will run. If you change nothing, none of the targets will run.


Example 5:

```
some_file: other_file
	echo "This will always run, and runs second"
	touch some_file

other_file:
	echo "This will always run, and runs first"
```

It will always run both targets, because `some_file` depends on `other_file`, which is never created.


Example 6:

```
#program from 2 files and one shared header
  
CFLAGS = -g

all : program

source1.o: source1.c  
	$(CXX) $(CFLAGS) -c source1.c
	
source2.o: source2.c  
	$(CXX) $(CFLAGS) -c source2.c
	
program: source1.o source2.o  
	$(CXX) $(CFLAGS) -o program source1.o source2.o
```

If you are using the proper variables (e.g., CXX and CFLAGS), then you can take advantage of make’s builtin rules for creating object files. For example, it knows how to properly make a .o file from a .c file.   Run `make — print-data-base` to see all the builtin rules.

The above program can be shortened with just one build rule, with the rest being implicit:

```
#program from 2 files and one shared header  
CFLAGS = -Wall  
   
program: source1.o source2.o  
	$(CXX) $(CFLAGS) -o program source1.o source2.o
```


### Make clean

`clean` is often used as a target that removes the output of other targets, but it is not a special word in Make. You can run `make` and `make clean` on this to create and delete `some_file`.


```
some_file: 
	touch some_file

clean:
	rm -f some_file
```

- It's a target that is not first (the default), and not a prerequisite. That means it'll never run unless you explicitly call `make clean`
- It's not intended to be a filename. If you happen to have a file named `clean`, this target won't run, which is a little weird because a file called `clean` is preventing make from cleaning. See `.PHONY` later in this tutorial on how to fix this.

### Variables

Variables can only be strings. You'll typically want to use `:=`, but `=` also works. 

Here's an example of using variables:

```
files := file1 file2


some_file: $(files)
	echo "Look at this variable: " $(files)
	touch some_file

file1:
	touch file1
file2:
	touch file2

clean:
	rm -f file1 file2 some_file
```

Single or double quotes have no meaning to Make. They are simply characters that are assigned to the variable. Quotes _are_ useful to shell/bash, though, and you need them in commands like `printf`. In this example, the two commands behave the same:

```
a := one two# a is set to the string "one two" (yes, don't add a space after two, else it will be captured into a too!)
b := 'one two' # Not recommended. b is set to the string "'one two'"

all:
	printf '$a'
	printf $b
```

Output:

```
❯ make
printf 'one two'
one twoprintf 'one two' 
one two%
```

By default, **Make echoes (prints) every recipe command to the terminal right before executing it**, after expanding any Make variables (`$a`, `$b`).

Better to write comments on the line before:

```
# a is set to the string "one two"
a := one two
# Not recommended. b is set to the string "'one two'"
b := 'one two'
all:
	@printf '$(a)\n'
	@printf $(b)
```

Output:

```
❯ make
one two
one two% 
```


Reference variables using either `${}` or `$()`:

```
x := dude

all:
	echo $(x)
	echo ${x}

	# Bad practice, but works
	echo $x 
```


### Automatic variables

There are also a variety of automatic variables that `make` uses. Here are 2 of them:

- **$@** is the target for the rule
- **$^** is the full list of dependencies

So, we can simplify things a little bit more:

```
#program from 2 files and one shared header
  
CFLAGS = -Wall

program: source1.o source2.o  
<TAB>$(CXX) $(CFLAGS) -o $@ $^
```

**By default `make` will run the first rule, so running make will by default run program rule.**



