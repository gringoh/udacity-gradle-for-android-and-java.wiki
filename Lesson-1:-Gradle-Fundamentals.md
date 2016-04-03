# Lesson 1: Gradle Fundamentals
## Build tool advantages
Advantages of using a build tool
* Portability: can be run in any system
* Automation: build with one command
* Repeatability: exactly the same steps every time

## Why Gradle?
* ...
* ...

## Command Line Gradle
* gradlew es un wrapper que descarga gradle si no lo tenemos instalado
* You can use the Gradle wrapper to run the `hello` task using: ./gradlew hello
* To tell Gradle to use this solution file as the build script instead of the
default build.gradle, use: ./gradlew -b solution.gradle hello
* gradle daemon to speed up. Para detenerlo: gradle --stop

## Groovy Fundamentals
Gradle build scripts are written in Groovy. Groovy is a language that runs on
the JVM that fills a hole for Java developers who need a scripting language.
It's terse, expressive, interoperates extremely well with Java, and has some
special features that make it ideally suited for creating domain specific
languages.

While we don't need to know a ton of Groovy to write Gradle build scripts, it
helps a lot to experiment a bit with the basics. Gradle provides its own
Groovy distribution, so we don't even need to install Groovy to get started.
We can just put our Groovy code in a build.gradle file, and then ask Gradle to
do anything that requires reading the build script.

Groovy is dynamically typed, which means type checking happens at runtime.
That also means you don't need to declare the types of variables.

## Task Dependencies and Ordering
* dependsOn "taskName"
* finalizedBy "taskName"
* mustRunAfter "taskName" used when running multiple tasks (it adds order)
* shouldRunAfter "taskName" used when running multiple tasks (it adds order)
* dependsOn = ["taskName", "taskName","taskName"]
* dependsOn = tasks.matching{task -> task.name.startsWith("taskName")}
* gradle tasks --all