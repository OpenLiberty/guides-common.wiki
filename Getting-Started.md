Welcome to the OpenLiberty Guides Team!

# Stage 1: Setting up your computer

1) [Git](https://help.github.com/articles/set-up-git/) - Know the Git Triangular Workflow and make sure it works on your local machine 
2) [Maven](https://maven.apache.org/index.html) - Install it and know the basics
3) [Asciidoc](https://asciidoctor.org/) - Install a text editor with the asciidoc compiler plugin, know the syntax

# Stage 2: Trying out some existed guides (Optional)
OpenLiberty website: https://openliberty.io/guides/

### Suggested order: 
1) REST Guide: [link](https://openliberty.io/guides/rest-intro.html)
2) MicroProfile Tutorial Series: [link](https://openliberty.io/guides/cdi-intro.html)

# Stage 3: Getting familiar with the writing style and principles
### Make sure you read the following wiki pages:
1) Guidelines for Structure and Styles: [link](https://github.com/OpenLiberty/guides-common/wiki/Guidelines-for-Structure-and-Styles)
2) Template of the guide: [link](https://raw.githubusercontent.com/OpenLiberty/guides-common/master/template.adoc)

# Stage 4: Detailed steps to start creating a new guide:
1) _**Proposing a topic**(Optional)_ Propose a topic of the guide, create an issue in `guides-commons` that describes the topic, get some feedback from the OpenLiberty team.
2) _**Cloning**_ - Clone the `guides-template` to your own workspace.
3) _**Developing**_ - Develop code and write tests that are based on the project structure in the `guides-template` in your own workspace. Write a guide that follows the template.adoc in the `guides-template`.
4) _**Updating the issue**_ - Update the issue that you created in step (1) for this guide, add the link that points to the repository that contains your complete draft of your guide, request for a member in the OpenLiberty team to approve your proposal. 
5) _**Creating a draft repo**_ - Request to create a draft guide repo named `draft-guide-{name}` in the public GitHub. Create a pull request that contains your commits for the guide. Request for a member in the OpenLiberty team to review your guide. 
6) _**Signing the license agreement**_ 
============================================================================================================

1) _**Creating the issue**_ - Get a guide's topic reviewed and approved, create an issue in `guides-commons`.
2) _**Researching**_ - When you first receive a new guide topic, first thing to do is researching about it.
3) _**Designing**_ - Design and show the prototype (better in code) to the team, get the approval from the architect so that you can proceed. Narrow down the design and focus of the guide content. Our guides generally have a working example scenario that is to be developed and tested automatically.
4) _**Sizing**_
(OPTIONAL) - Break down the guide and create issues under the main issue of your topic, size your issues (estimate completion time/work).
5) _**Creating a draft repo**_ - Create a draft guide repo named `draft-guide-{name}` in the public GitHub.
The draft repo should be a copy of the template repo to start with.  Get the basic project structure ready in your first commit.
6) _**Developing**_ - Develop code in the finish folder. 
7) _**Testing**_ - Write tests in the finish folder.
8) _**Getting Content Approval**_ - Ask the architect to review the code, only if the code meets requirements, proceed with next step. 
9) _**Writing the guide**_ - Write the guide in the README.adoc. 

# Stage 5: Review process
Each reviewer should sign off items in this [checklist](https://github.com/OpenLiberty/guides-common/wiki/Review-Checklist)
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