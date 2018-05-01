The following are general rules of thumb that will help you write concise, good looking, and well organized guides.

# Listing blocks (code snippets, output, etc.)

Put everything in single listing blocks. A new layout is the new works which will make everything look pretty :) Don't worry about extremely long code snippets, it won't be a problem once this new layout is implemented.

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

## Explaining the code

You can refer to pieces of code form your listing block via method names, class names, annotations, etc. If a piece of code cannot be referred to by some general name, then it can be listed again for clarity. However, try to not list pieces of code that are more than 3 lines long.

Where extending a file from an earlier guide, take the following approach:
1.  Don't include the file in the start directory
2.  Provide the whole file in the guide instructions
3.  Instruct the reader to create the file in the start directory
4.  Only describe the pieces relevant to the guide
5.  Reference the guide where the rest of the code is described

Example:
```
Create the JAX-RS resource class in the src/main/java/io/openliberty/guides/rest/PropertiesResource.java file:
```

# Language

## Conciseness
Edit. Edit. Edit. Whatever you write first will always include redundant words, sentences, or even paragraphs. So edit it down.

Why?

* A long guide is off-putting to even the most eager reader.
* You're wasting the user's time if they're reading words that don't add to their understanding. They're here to learn, not to read your prose.

(needs examples of sentences or paragraphs re-written to be more concise)

## Explain concepts clearly (but concisely)

Explain any concepts that are the target audience (specific to the guide) is unlikely to understand already. This is one of the hardest parts. After you've removed all the redundant words, consider whether anything actually needs explaining more.

(needs why and examples)

## Tense

Use the present tense almost all the time (including describing the functioning of some code when it's compiled, even though it's not strictly compiled yet). Only use the future tense when something is literally in the future when reading the guide.

Why?

The future tense (in English, at least) makes for clumsy, cluttered sentences ("When you click the button, the UI will turn green." means the same as "When you click the button, the UI turns green." but using more words). More importantly, it can make more complex sentences harder to read and understand.

Example:

* Yes: https://openliberty.io/guides/rest-intro.html[The test class uses the properties to get the application details]
* No: The test class will use the properties to get the application details
* Yes: https://openliberty.io/guides/rest-intro.html[You will learn how to build and test a simple REST service.]

## Voice (active vs passive)

Write in an 'active voice'. Don't write like you were taught to write science reports at school.

Why?

Passive sentences are often harder to read and understand. They're also often longer (see 'Conciseness').

Example:

* Yes: https://openliberty.io/guides/microprofile-intro.html[implement the @GET annotated methods:]
* No: The @GET annotated methods are implemented in the following code:

(needs better examples)

## Pronouns

Avoid using 'we' and 'I' in guides. Use 'you' when necessary but don't overdo it.

Why?

It's generally not clear who 'we' and 'I' are. In a blog post, which is more personal, it's clear who the author is. Even though we're writing the guides to be more conversational than normal doc, 'we' and 'I' often isn't necessary. Also, sentences with 'we' and 'I' in them tend to be a bit longer and don't say as much  (see 'Conciseness').

Examples:

* Yes: https://openliberty.io/guides/microprofile-intro.html[The fastest way to work through this guide is to clone the git repository and use the starting project that is provided in the start directory.]
* No: We have provided some files for you to make this tutorial easier to consume so clone the git repository and...

(needs better examples)

## Contractions

Use common contractions (e.g. it's) but don't use weird, clumsy ones (e.g. wouldn't've).

Why?

It makes the writing more conversational and less dry. "Let's" can https://openliberty.io/guides/rest-intro.html[make the text more sympathetic] but use it sparingly because it could just be patronising if used a lot.

Examples:

(need examples)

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
5. Create all the directories for the user but **NOT** the files. In order for git to track empty directories, place an empty file into them called `.gitkeep`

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
- `.gitkeep` if necessary should be in each directory that is meant to be empty.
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

# Writing tests
- When using the `assertEquals()` method, always define the expected and actual results as separate variable. For example:
```
int expected = 3;
int actual = <your code>;
assertEquals("Message here", expected, actual)
```

# Other
- Don't use \`\` in section headers; ie. don't write "Creating `filename` class" but instead write "Creating filename class"
- Wrap lines at 100 characters. This is required to maintain readability in editors and on the website.
- Use 4 spaces instead of tabs for indentation