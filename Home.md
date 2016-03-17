# The RethinkDB-Elixir wiki!
  * RethinkDB-Elixir, is a pipline enabled (see note below) [Rethinkdb](http://www.rethinkdb.com/) 2.0+ client that's implemented in Elixir.  It utilizes the Rethinkdb JSON client protocol, and replaces an [older driver](https://github.com/azukiapp/elixir-rethinkdb) that utilized protocol buffers.

### Getting Started With RethinkDB-Elixir


>[ Beginners Tip! ] When working with RethinkDB-Elixir, please keep in mind that it doesn't implement ORM functionality like [Thinky](https://thinky.io/), and generally mimics the behavior of the ReQL data explorer. It's often very useful to prototype your query in the ReQL explorer before writing your RethinkDB-Elixir code.


  * [Setup A RethinkDB-Elixir Project](Setup-A-RethinkDB-Elixir-Project)
  * [Ten minute guide with RethinkDB-Elixir](Ten-minute-guide-with-RethinkDB-Elixir)

###  Using RethinkDB-Elixir with frameworks
  *  [A tutorial that uses the Phoenix Web Framework](http://manukall.de/2015/04/25/building-a-simple-chat-app-in-elixir-with-phoenix-and-rethinkdb/).  Please note that this tutorial doesn't currently work with newer version of the RethinkDB-Elixir driver.
  *  [Getting Started with RethinkDB and the Phoenix Framework - Introduction](https://medium.com/@ryanswapp/getting-started-with-rethinkdb-and-the-phoenix-framework-f55d767b9b07)
  *  [Getting Started with RethinkDB and the Phoenix Framework - Build an App](https://medium.com/@ryanswapp/getting-started-with-rethinkdb-and-the-phoenix-framework-building-an-app-a952d2c4c491) This tutorial shows you how to set up a supervised connection to database and convert controller code to use RethinkDB

---
**Note:**
<br />
"Pipeline Enabled" - This driver, unlike the official Rethinkdb drivers, takes advantage of connection pipelining, where multiple requests can be sent across the same connection and will be processed in parallel.  This is distinctly different than an Elixir [pipeline](http://elixir-lang.org/getting-started/mix-otp/docs-tests-and-pipelines.html#pipelines).