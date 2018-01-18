The following are general rules of thumb that will help you write concise, good looking, and well organized guides.

# Listing blocks (code snippets, output, etc.)

If a piece of code can be removed from your class/file/whatever without breaking anything, then it can be separated into its own listing block. Otherwise, put all of your code into a single listing block and follow it with explanations.

Must be in a single listing block:
- classes where methods depend on each other
- small classes

Can be separated into multiple listing blocks:
- JUnit class (separate each test case)
- build files (Maven, Gradle, etc)

## Things you should not put in listing blocks

Never list any utility classes/files/etc. These are meant to help with the main implementation, so there is no need to cover them in detail. Instead, mention that they exist, briefly state what they are used for, and tell the user where they can find them. Add detailed comments into these files so if a user does become curious about them, then they can read these comments for good reference. Example:
```
Finally, we are giving you two utility components: a `InventoryUtil` 
class and the `JsonMessages` enum. Both of these can be found under 
`src/main/java/io/openliberty/guides/microprofile/util`.

- The `InventoryUtil` class is responsible for communicating with 
the `system` service to retrieve JVM system properties for a particular 
host that exposes them. Read the Javadoc provided in this class for
more information about its methods.
- The `JsonMessages` enum is used to build JSON Java objects for various 
error cases. Currently its only used to build an error JSON whenever a 
particular host does not exist or is not running the `system` service.
```

## Styling listing blocks

- Add `role="no_copy"` to listing blocks that shouldn't need to be copied by the user. Example:
```
[source, role="no_copy"]
----
this is not important
----
```
- Don't prepend `$` to the start of all commands in listing blocks. **UNLESS** the command output is also included in the same listing block. Example:
```
$ docker ps
CONTAINER ID        IMAGE               CREATED             STATUS              NAMES
2720cea71700        ol-runtime          2 seconds ago       Up 1 second         rest-app
```

# Explaining code

- If your listing block is small and does only one function (ex. Maven dependency, JUnit test case, etc.), then just explain what it does underneath.
- If your listing block is large and cannot be separated into smaller bits, then refer to pieces of code via method names, class names, annotations, etc. If a piece of code cannot be referred to by some general name, then it can be listed again for clarity. However, try to not list pieces of code that are more than 3 lines long.

Example of small listing block:
![](https://i.imgur.com/t2cyC09.png)

Example of large listing block:
![](https://i.imgur.com/cILjnyH.png)

# Language

- Try to always write in present tense. The only exception here is when a user is yet to do something (ex. "You will learn").
- Using "we" is allowed, but it should be used sparingly; ie. don't write from the "we" perspective.
- Using "let's" is allowed, but it should be used sparingly; ie. don't write "Next, let's implement..." over and over again.

Using "we" good:
```
We also provided the <file1> and <file2> files for your convenience. 
You can find these under <path>. Feel free to read through them for reference.
```

Using "we" bad:
```
Next, we'll create the test class.
```

Using "let's" good:
```
Let's break this down...
```

Using "let's" bad:
```
Let's implement the <class> class.... Next, let's implement 
the <class> class... Finally, let's implement ...
```

# Project structure
1. Main build file (`pom.xml`, `gradle.build`) in the guide root directory.
2. Each module is to be under its own directory under `src/io/openliberty/guides/`. For example, `src/io/openliberty/guides/inventory`.
3. A common directory `src/io/openliberty/guides/common` is to be used to keep any common files for all modules.
4. Continuing from (3), each module may overwrite the common files under the `common` directory or have its own utility files. These must be stored under the `util` directory under the module directory; ie. `src/io/openliberty/guides/inventory/util`.

Example:
```
finish
├── pom.xml
└── src
    ├── main
    │   ├── java
    │   │   └── io
    │   │       └── openliberty
    │   │           └── guides
    │   │               ├── common
    │   │               │   └── JsonMessages.java
    │   │               ├── inventory
    │   │               │   ├── InventoryApplication.java
    │   │               │   ├── InventoryManager.java
    │   │               │   ├── InventoryResource.java
    │   │               │   └── util
    │   │               │       └── InventoryUtil.java
    │   │               └── system
    │   │                   ├── PropertiesResource.java
    │   │                   └── SystemApplication.java
    │   ├── liberty
    │   │   └── config
    │   │       └── server.xml
    │   └── webapp
    │       ├── META-INF
    │       │   └── MANIFEST.MF
    │       ├── WEB-INF
    │       │   └── web.xml
    │       └── index.html
    └── test
        └── java
            └── it
                └── io
                    └── openliberty
                        └── guides
                            └── inventory
                                └── EndpointTest.java
```

# What to commit
The guide repository must contain (at least) the following files/directories:
- `start` directory containing the starting point of the guide with all the base code the user needs. This may include the base application, any utility components, etc.
- `finish` directory containing the finished application/what the user will build. A user must be able to go into this directory and execute a build without any failures.
- `README.adoc` file (this is your actual guide asciidoc).
- `LICENCE` file.

Additional things:
- `.gitignore` if necessary should be in the root of the repository.
- `.gitkeep` is necessary should be in each directory that is meant to be empty.
- `resources` directory if necessary should be placed in the root of the repository to store any images or other resources that are needed to compile the asciidoc.

Example of `start` directory:
```
start
├── pom.xml
└── src
    ├── main
    │   ├── java
    │   │   └── io
    │   │       └── openliberty
    │   │           └── guides
    │   │               ├── common
    │   │               │   └── JsonMessages.java
    │   │               ├── inventory
    │   │               │   └── util
    │   │               │       └── InventoryUtil.java
    │   │               └── system
    │   │                   ├── PropertiesResource.java
    │   │                   └── SystemApplication.java
    │   ├── liberty
    │   │   └── config
    │   │       └── server.xml
    │   └── webapp
    │       ├── META-INF
    │       │   └── MANIFEST.MF
    │       ├── WEB-INF
    │       │   └── web.xml
    │       └── index.html
    └── test
        └── java
            └── it
                └── io
                    └── openliberty
                        └── guides
                            └── inventory
                                └── .gitkeep
```

Example of `finish` directory:
```
finish
├── pom.xml
└── src
    ├── main
    │   ├── java
    │   │   └── io
    │   │       └── openliberty
    │   │           └── guides
    │   │               ├── common
    │   │               │   └── JsonMessages.java
    │   │               ├── inventory
    │   │               │   ├── InventoryApplication.java
    │   │               │   ├── InventoryManager.java
    │   │               │   ├── InventoryResource.java
    │   │               │   └── util
    │   │               │       └── InventoryUtil.java
    │   │               └── system
    │   │                   ├── PropertiesResource.java
    │   │                   └── SystemApplication.java
    │   ├── liberty
    │   │   └── config
    │   │       └── server.xml
    │   └── webapp
    │       ├── META-INF
    │       │   └── MANIFEST.MF
    │       ├── WEB-INF
    │       │   └── web.xml
    │       └── index.html
    └── test
        └── java
            └── it
                └── io
                    └── openliberty
                        └── guides
                            └── inventory
                                └── EndpointTest.java
```

# Other
- Don't use \`\` in section headers; ie. don't write "Creating `filename` class" but instead write "Creating filename class"