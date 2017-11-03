How to clone, edit, test, and publish changes to guides.

An [Open Liberty guide](https://openliberty.io/guides/) lives in its own GitHub repository (e.g. the [Creating a RESTful web service guide](https://openliberty.io/guides/rest-intro.html) lives in the [openliberty/guide-rest-intro](https://github.com/OpenLiberty/guide-rest-intro) repository). In the repository is the text of the guide (in the README.adoc) and the sample code (in the `start` and `finish` directories).

## Set up your test environment (one-time set up)

1. Install [Docker](https://www.docker.com/community-edition#/download).
2. Download a Docker image containing all the software you need to run a local test site of OpenLiberty.io. In a terminal: `docker pull lauracowen/jekyll`
3. Create a directory to work in. For example, I'm working `/Users/laura/github/openliberty/` so substitute your directory path when you see that in the examples below.
4. In a terminal, move to the directory you just created: `git clone git clone https://github.com/OpenLiberty/openliberty.io`
5. `docker run --name jekyll_site -it -d -p 4000:4000 -v /Users/laura/github/openliberty/openliberty.io/src/main/content:/home/jekyll jekyll`
6. In a web browser, visit: `http://0.0.0.0:4000` (it might take up to 40 seconds to start properly so give it a minute)
    In your web browser, can see the Open Liberty website running on your local machine in Docker. If you navigate to the Guides section of the site, there are no guides. That's because the guides live in separate git repositories and you haven't cloned them yet.
7. In the terminal, move to the content part of your local copy of the Open Liberty website: `cd openliberty.io/src/main/content`
8. Create a directory called `guides`: `mkdir guides`

## Editing guides (repeat for each guide)

1. On the GitHub.com website, fork the repository of the guide you want to edit:
  1. Log into your GitHub.com account.
  2. Find the repository for the guide (I'm using the REST guide as an example here).
  3. At the top of the page, click the **Fork** button. This creates a copy of the repository in your account. ([Find out more about forks](https://help.github.com/articles/fork-a-repo/).)
  4. Clone the forked repository to your machine; e.g. `git clone https://github.com/lauracowen/guide-rest-intro.git`. You should now have a directory at `/Users/laura/github/openliberty/openliberty.io/src/main/content`
2. 


For example: `git clone https://github.com/OpenLiberty/guide-rest-intro.git`
2. 

5. 

6. Clone the repository of the guide you want to edit; for example: `git clone https://github.com/OpenLiberty/guide-rest-intro.git`



