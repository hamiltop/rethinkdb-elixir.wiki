### Use The Mix Utility
[Elixir](http://elixir-lang.org/), Like other languages, it can be used interactively from a shell environment, or with scripts in a similar fashion to Python, Ruby, and others.  However, it's most often used in a complete project using the "[Mix](http://elixir-lang.org/getting-started/mix-otp/introduction-to-mix.html)" utility.  It's important to be familiar with using [Mix](http://elixir-lang.org/getting-started/mix-otp/introduction-to-mix.html), as it will be the foundation of the majority of your Elixir projects. 

> In a nutshell, **[Mix](http://elixir-lang.org/getting-started/mix-otp/introduction-to-mix.html)** is a 
> build tool that provides tasks for creating, compiling, testing Elixir projects, as well as handling dependencies, and more. 

### An Example Project
Lets create an example project that gets us ready to use the ExrethinkDB driver.  Naturally, you need to have [Erlang](http://www.erlang.org), and [Elixir](http://elixir-lang.org/) installed and working properly before proceeding.  This guide also assumes that you are using a *nix based operating system like Ubuntu Linux.

1. Open a terminal window (ctrl + alt + t).
2. Create a directory for your project:
 
```$mkdir example1```

3. Change into the project directory: 

```$cd example1/```

4. Generate the project with Mix:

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



