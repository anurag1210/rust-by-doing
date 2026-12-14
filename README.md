# All the Rust Learning

Rust is important because it gives you C or C++-level speed and low-level control while catching memory and concurrency bugs at compile time, without needing a garbage collector

Cargo is Rust's build in system and package manager . Most Rustaceans use this tools to manage their projects because Cargo handles a lot of tasks for you as we are building our code.


# Important 
 If you started a project that doesn’t use Cargo, as we did with the “Hello, world!” project, you can convert it to a project that does use Cargo. Move the project code into the src directory and create an appropriate Cargo.toml file. One easy way to get that Cargo.toml file is to run cargo init, which will create it for you automatically.

 Running cargo build for the first time also causes Cargo to create a new file at the top level: Cargo.lock. This file keeps track of the exact versions of dependencies in your project. This project doesn’t have dependencies, so the file is a bit sparse. You won’t ever need to change this file manually; Cargo manages its contents for you.

 cargo check is much faster than cargo build because it skips the step of producing an executable. If you’re continually checking your work while writing the code, using cargo check will speed up the process of letting you know if your project is still compiling! As such, many Rustaceans run cargo check periodically as they write their program to make sure it compiles. Then, they run cargo build when they’re ready to use the executable.

 Recap
  We can create a project using cargo new.
  We can build a project using cargo build.
  We can build and run a project in one step using cargo run.
  We can build a project without producing a binary to check for errors using cargo check.
  Instead of saving the result of the build in the same directory as our code, Cargo stores it in the target/debug directory.

 When your project is finally ready for release, you can use cargo build --release to compile it with optimizations. This command will create an executable in target/release instead of target/debug. The optimizations make your Rust code run faster, but turning them on lengthens the time it takes for your program to compile. This is why there are two different profiles: one for development, when you want to rebuild quickly and often, and another for building the final program you’ll give to a user that won’t be rebuilt repeatedly and that will run as fast as possible. If you’re benchmarking your code’s running time, be sure to run cargo build --release and benchmark with the executable in target/release.

 In rust the variables are mutable by default meaning once we give the variable a value, the value wont change, to make the variables mutable we add mut before the variables name :
 eg : let mut bananas=5// mutable 