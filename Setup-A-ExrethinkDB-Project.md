### Use The Mix Utility
[Elixir](http://elixir-lang.org/), Like other languages, can be used interactively from a shell environment, or with scripts in a similar fashion to Python, Ruby, and others.  However, it's most often used in a complete project using the "[Mix](http://elixir-lang.org/getting-started/mix-otp/introduction-to-mix.html)" utility.  It's important to be familiar with using [Mix](http://elixir-lang.org/getting-started/mix-otp/introduction-to-mix.html), as it will be the foundation of the majority of your Elixir projects. 

> In a nutshell, **[Mix](http://elixir-lang.org/getting-started/mix-otp/introduction-to-mix.html)** is a 
> build tool that provides tasks for creating, compiling, testing, handling dependencies, and more. 

### An Example Project
Lets create an example project that gets us ready to use the ExrethinkDB driver.  Naturally, you need to have [Erlang](http://www.erlang.org), and [Elixir](http://elixir-lang.org/) installed and working properly before proceeding.  This guide also assumes that you are using a *nix based operating system like Ubuntu Linux.

* Open a terminal window (ctrl + alt + t).
* Create a directory for your project:
 
  ```$mkdir example1```

* Change into the project directory: 

  ```$cd example1/```

* Generate the project with Mix:

```
example1$ mix new ex1 --module EX1
```
```
* creating README.md
* creating .gitignore
* creating mix.exs
* creating config
* creating config/config.exs
* creating lib
* creating lib/ex1.ex
* creating test
* creating test/test_helper.exs
* creating test/ex1_test.exs

Your mix project was created successfully.
You can use mix to compile it, test it, and more:

    cd ex1
    mix test

Run `mix help` for more commands.

```

* As noted at the end of the generated project console log, you should change into the project directory, and run the mix text command just to verify that the project is setup and working properly.

```
$ cd ex1
```
```
$ mix test
```
```
Compiled lib/ex1.ex
Generated ex1 app
.

Finished in 0.03 seconds (0.03s on load, 0.00s on tests)
1 tests, 0 failures

Randomized with seed 216553
```
Note: If everything is working properly, you should have similar results.

* Edit the **mix.exs** file so that it includes the ExrethinkDB driver as project dependency.  This can be done with any text editor you have available.  Once you have the file open in the text editor, add the following line in the "Dependencies" section, and save the file.

```
  defp deps do
    [{:exrethinkdb, github: "hamiltop/exrethinkdb"}]
  end
```

* Now we are ready to use the Mix utility to get the ExrethinkDB driver, and get it ready for use in the project.  From the project directory execute the following commands:

- Use Mix to check for dependencies.
```
example1/ex1$ mix deps
```
```
* exrethinkdb (git://github.com/hamiltop/exrethinkdb.git)
  the dependency is not available, run `mix deps.get`
```
- You will notice that the ExrethinkDB driver dependency is not not available, so lets get it:

```
example1/ex1$ mix deps.get
```
```
* Getting exrethinkdb (git://github.com/hamiltop/exrethinkdb.git)
Cloning into '/home/youruseraccount/example1/ex1/deps/exrethinkdb'...
remote: Counting objects: 292, done.        
remote: Compressing objects: 100% (77/77), done.        
remote: Total 292 (delta 30), reused 0 (delta 0), pack-reused 213        
Receiving objects: 100% (292/292), 57.47 KiB | 0 bytes/s, done.
Resolving deltas: 100% (121/121), done.
Checking connectivity... done.
Running dependency resolution
Dependency resolution completed successfully
  poison: v1.4.0
* Getting poison (Hex package)
Checking package (https://s3.amazonaws.com/s3.hex.pm/tarballs/poison-1.4.0.tar)
Using locally cached package
Unpacked package tarball (/home/youruseraccount/.hex/packages/poison-1.4.0.tar)

``` 

- When we execute the "$mix deps" command again we notice that the dependency build is outdated.
```
 example1/ex1$ mix deps
```
```
* poison (Hex package)
  locked at 1.4.0 (poison)
  the dependency build is outdated, please run `mix deps.compile`
* exrethinkdb (git://github.com/hamiltop/exrethinkdb.git)
  locked at a533eaf
  the dependency build is outdated, please run `mix deps.compile`
```
- To resolve the outdated build issue, all we need to do is follow the instructions at the end of the last commands output.  You will notice that the next command in this process is usually there to guide us; a nice touch from the great people working on Elixir.  Another nice touch, is that fact that **Mix** is also resolving the **[poison](https://hex.pm/packages/poison)** dependency that's required by ExrethinkDB with out our intervention. 

```
example1/ex1$ mix deps.compile
```
```
==> poison
Compiled lib/poison.ex
Compiled lib/poison/parser.ex
Compiled lib/poison/decoder.ex
Compiled lib/poison/encoder.ex
Generated poison app
==> exrethinkdb
Compiled lib/exrethinkdb/lambda.ex
Compiled lib/exrethinkdb/query/macros.ex
Compiled lib/exrethinkdb.ex
Compiled lib/exrethinkdb/connection.ex
Compiled lib/exrethinkdb/query/joins.ex
Compiled lib/exrethinkdb/query/string_manipulation.ex
Compiled lib/exrethinkdb/query/math_logic.ex
Compiled lib/exrethinkdb/response.ex
Compiled lib/exrethinkdb/query.ex
Generated exrethinkdb app
```
- When we execute the **mix deps** command again, we find that ExrethinkDB and [Poison](https://hex.pm/packages/poison) are ready to go.

```
example1/ex1$ mix deps
```
```
* poison 1.4.0 (Hex package)
  locked at 1.4.0 (poison)
  ok
* exrethinkdb 0.0.2 (git://github.com/hamiltop/exrethinkdb.git)
  locked at a533eaf
  ok

```

### Updating ExrethinkDB and other dependancies.

-  As ExrethinkDB, and other libraries evolve they need to be updated to the newest version.  One way to do this is as follows:

```
example1/ex1$ mix deps.update --all
```
```
* Updating exrethinkdb (git://github.com/hamiltop/exrethinkdb.git)
Running dependency resolution
Dependency resolution completed successfully
  poison: v1.4.0
```
```
example1/ex1$ mix deps
```
```
* poison 1.4.0 (Hex package)
  locked at 1.4.0 (poison)
  ok
* exrethinkdb (git://github.com/hamiltop/exrethinkdb.git)
  locked at a533eaf
  the dependency build is outdated, please run `mix deps.compile`
```
```
example1/ex1$ mix deps.compile
```
```
example1/ex1$ mix deps
```
```
* poison 1.4.0 (Hex package)
  locked at 1.4.0 (poison)
  ok
* exrethinkdb 0.0.2 (git://github.com/hamiltop/exrethinkdb.git)
  locked at a533eaf
  ok
```
- The findal **mix deps** command indicates that everything is up to date and ready to use.

### Compiling the example module, EX1, from the Elixir interactive shell.

-  You can compile the example module from the interactive shell **[$iex](http://elixir-lang.org/getting-started/introduction.html)** with these simple commands.

- From the project directory start the interactive shell:
```
example1/ex1$ iex
```
```
Erlang/OTP 17 [erts-6.4] [source-2e19e2f] [64-bit] [smp:8:8] [async-threads:10] [hipe] [kernel-poll:false]

Interactive Elixir (1.0.4) - press Ctrl+C to exit (type h() ENTER for help)
iex(1)> 
```
- Once **[$iex](http://elixir-lang.org/getting-started/introduction.html)** is up and running, you can compile the module.

```
iex(1)> c "ex1.ex","lib"
```
```
[EX1]
```
- If we examine the compilation command we can break it down into it's individual components:
* The "c" in the above command stands for compile.  
* "ex1.ex" is the file name of the module that was auto generated by the "Mix" command.
* "lib" is the directory that the module file is located at in the project.
- You can start adding your code to the ex1.ex file. Just remember to re-compile the module after each change.

## Next Steps:
- [Work through the ten minute guide](Ten-minute-guide-with-RethinkDB-and-ExrethinkDB).









