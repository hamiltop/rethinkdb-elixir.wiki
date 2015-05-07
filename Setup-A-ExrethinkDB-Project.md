### Use The Mix Utility
[Elixir](http://elixir-lang.org/), Like other languages, it can be used interactively from a shell environment, or with scripts in a similar fashion to Python, Ruby, and others.  However, it's most often used in a complete project using the "[Mix](http://elixir-lang.org/getting-started/mix-otp/introduction-to-mix.html)" utility.  It's important to be familiar with using [Mix](http://elixir-lang.org/getting-started/mix-otp/introduction-to-mix.html), as it will be the foundation of the majority of your Elixir projects. 

> In a nutshell, **[Mix](http://elixir-lang.org/getting-started/mix-otp/introduction-to-mix.html)** is a 
> build tool that provides tasks for creating, compiling, testing Elixir projects, as well as handling dependencies, and more. 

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

$ mix test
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




