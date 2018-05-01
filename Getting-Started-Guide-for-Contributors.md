Welcome to the OpenLiberty Guides Team!

# Stage 1: Setting up your computer

1) Git - Know the Git Triangular Workflow and make sure it works on your local machine 
2) Maven - Install it and know the basics
3) Asciidoc - Install a text editor with the asciidoc compiler plugin, know the syntax

# Stage 2: Trying out some existed guides
OpenLiberty website: https://openliberty.io/guides/

### Suggested order: 
1) REST Guide: [link](https://openliberty.io/guides/rest-intro.html)
2) MicroProfile Tutorial Series: [link](https://openliberty.io/guides/cdi-intro.html)

# Stage 3: Getting familiar with the writing style and principles
### Make sure you read the following wiki pages:
1) General writing style/tone/grammar: [link](https://github.com/OpenLiberty/guides-common/wiki/Writing-style-guidance)
2) Template of the guide: [link](https://raw.githubusercontent.com/OpenLiberty/guides-common/master/template.adoc)
3) How to refer to a code snippet, how to explain the code, project structure that you must follow: [link](https://github.com/OpenLiberty/guides-common/wiki/Getting-started)

# Stage 4: Detailed steps to start creating a new guide:
1) _**Researching**_ - When you first receive a new guide topic, first thing to do is researching about it.
2) _**Creating issues**_ - Break down the guide and create issues under the epic of your topic.
3) _**Designing**_ - Design and show the prototype (better in code) to the team, get the approval from the architect so that you can proceed.
4) _**Sizing**_ - Size your issues (estimate completion time/work).
5) _**Creating a draft repo**_ - Create a draft guide repo named `draft-guide-{name}` in the public GitHub.
6) _**First commit**_ - Determine what your start code is; Get the basic project structure ready based on the template repo in your first commit, such as the start and finish folders (same content), template README.adoc and .gitignore files...
7) _**Developing**_ - Develop code in the finish folder
8) _**Testing**_ - Write tests in the finish folder
9) _**Getting Content Approval**_ - Ask the architect to review the code, only if the code meets requirements, proceed with next step.
10) _**Writing the guide**_ - Write the guide in the README.adoc

# Stage 5: Review process

1) Peer Review - Review by a member in the team
2) Content Review - Review by the architect for the guide content
3) SME Review - Review by SME for technical accuracy and feedback
4) User Review - Review and walkthrough by a non-SME (e.g. new user, less experienced person) to ensure the guide works, and that the structure makes sense and is usable
5) ID Review - Review and editing for language
6) Pre-publishing Test Review - Review the final version of the guide before publishing, make sure code and guide work perfectly fine
7) Post-publishing Test Review - Review the published guide, make sure everything displays properly

For detailed descriptions about reviews: [link](https://github.ibm.com/was-liberty/openliberty-guides-team/wiki/Review-Process-and-Requirements)


# Stage 6: Post-Publishing Maintainance
1) Fix any issues opened by the public as soon as possible.
2) Update feature versions.
3) Propagate updates from other guides accordingly.
