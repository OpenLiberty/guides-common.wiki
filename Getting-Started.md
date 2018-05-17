Welcome to the OpenLiberty Guides Team!

# Stage 1: Setting up your computer

1) [Git](https://help.github.com/articles/set-up-git/) - Know the Git Triangular Workflow and make sure it works on your local machine 
2) [Maven](https://maven.apache.org/index.html) - Install it and know the basics
3) [Asciidoc](https://asciidoctor.org/) - Install a text editor with the asciidoc compiler plugin, know the syntax

# Stage 2: Trying out some existed guides (Optional)
Published guides on openliberty.io are examples that can be referenced.
See our OpenLiberty website: https://openliberty.io/guides/

### Suggested order: 
1) REST Guide: [link](https://openliberty.io/guides/rest-intro.html)
2) MicroProfile Tutorial Series: [link](https://openliberty.io/guides/cdi-intro.html)

# Stage 3: Getting familiar with the writing style and principles

### Know your audience!

If the guide is introductory, make sure it explains the basic concepts of the technology. Test it out on someone who is new to the technology to make sure you haven't missed anything. Equally, don't include unnecessary information that doesn't help them to learn about the technology - that's just confusing and overwhelming.

### Guide structure and template

The aim is to get the user doing something as quickly as possible. We do this in two ways:

* Provide a `start` directory in the repository.
    This contains files that the user needs to run the sample code but aren't relevant to the topic of the guide.  When the user has completed all the tasks in the guide text, their project should be identical to the project in the `finish` project.

* Make sure the user can run some sample code as soon as possible.
    For example, in the REST guide, the user learns how to write tests for the app after having first run the basic code to see how it works.

Make sure to follow the [Template of the Guide](https://raw.githubusercontent.com/OpenLiberty/guides-common/master/template.adoc).

### Get to know the writing styles
Make sure you read the [Guidelines for Structure and Styles](https://github.com/OpenLiberty/guides-common/wiki/Guidelines-for-Structure-and-Styles)


# Stage 4: Detailed steps to start creating a new guide:
1) _**Proposing a topic(Optional)**_ 

Propose a topic of the guide, create an issue in [guides-commons](https://github.com/OpenLiberty/guides-common/issues) that describes the topic, get some feedback from the OpenLiberty team.

2) _**Cloning**_ 

Clone the `guides-template` to your own workspace.

3) _**Developing**_ 

Develop code and write tests that are based on the project structure in the `guides-template` in your own workspace. Write a guide that follows the template.adoc in the `guides-template`.

4) _**Requesting for the approval**_ 

Open a new issue in the `guides-common`, add a link that points to the repository which contains your complete draft of your guide, request for a member in the OpenLiberty team to approve your proposal. 

5) _**Signing the license agreement**_ 

You will contribute the guide via a pull request, so you must signoff on the [Individual Contributor License Agreement](https://github.com/OpenLiberty/open-liberty/blob/master/cla/open-liberty-cla-individual.pdf). If you are doing this as part of your job you may also wish to get your employer to sign a CCLA [Corporate Contributor License Agreement](https://github.com/OpenLiberty/open-liberty/blob/master/cla/open-liberty-cla-corporate.pdf). Instructions how to sign and submit these agreements are located at the top of each document.

6) _**Creating a pull request**_ 

Request to create a draft guide repo named `draft-guide-{name}` in the public GitHub. After we obtain the signed CLA, you are welcome to open a pull request that contains your commits for the guide, and the team will be notified for review. 

# Stage 5: Review process

Before proceeding further, you should check off items in this [checklist](https://github.com/OpenLiberty/guides-common/wiki/Review-Checklist).

1) **Peer Review(Optional)** - Review by a member in the team
2) **Content Review(Optional)** - Review by the architect for the guide content
3) **SME Review** - Review by SME for technical accuracy and feedback
4) **User Review** - Review and walkthrough by a non-SME (e.g. new user, less experienced person) to ensure the guide works, and that the structure makes sense and is usable
5) **Information Development Review** - Review and editing for language
6) **Pre-publishing Test Review** - Review the final version of the guide before publishing, make sure code and guide work perfectly fine
7) **Post-publishing Test Review** - Review the published guide, make sure everything displays properly

For detailed descriptions about reviews: [link](https://github.com/OpenLiberty/guides-common/wiki/Review-Process)

# Stage 6: Post-Publishing Maintainance
1) Fix any issues opened by the public as soon as possible.
2) Update feature versions.
3) Propagate updates from other guides accordingly.
4) If you want to make changes to published guides, see the [link](https://github.com/OpenLiberty/guides-common/wiki/Making-changes-to-published-guides)