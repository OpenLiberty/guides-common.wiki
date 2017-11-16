How to clone, edit, test, and publish changes to guides.

An [Open Liberty guide](https://openliberty.io/guides/) lives in its own GitHub repository (e.g. the [Creating a RESTful web service guide](https://openliberty.io/guides/rest-intro.html) lives in the [openliberty/guide-rest-intro](https://github.com/OpenLiberty/guide-rest-intro) repository). In the repository is the text of the guide (in the README.adoc) and the sample code (in the `start` and `finish` directories).

## Set up your test environment (one-time set up)

1. Install [Docker](https://www.docker.com/community-edition#/download).
2. Download a Docker image containing all the software you need to run a local test site of OpenLiberty.io. In a terminal: `docker pull lauracowen/jekyll`
3. Create a directory to work in. For example, I'm working in `/Users/laura/github/openliberty/` so substitute your directory path when you see that in the examples below.
4. In a terminal, move to the directory you just created: `git clone https://github.com/OpenLiberty/openliberty.io`
5. In the terminal:

    Mac/Linux: `docker run --name jekyll_site -it -d -p 4000:4000 -v /Users/laura/github/openliberty/openliberty.io/src/main/content:/home/jekyll lauracowen/jekyll`

    Windows: `docker run --name jekyll_site -it -d -p 4000:4000 -v /c/Users/laura/github/openliberty/openliberty.io/src/main/content:/home/jekyll lauracowen/jekyll`
6. In a web browser, visit: `http://localhost:4000` (it might take up to 40 seconds to start properly so give it a minute)
    Check that you can see the Open Liberty website, which is running on your local machine in Docker, in your browser. If you navigate to the Guides section of the site, there are no guides. That's because the guides live in separate git repositories and you haven't cloned them yet.
7. In the terminal, move to the content part of your local copy of the Open Liberty website: `cd openliberty.io/src/main/content`
8. Create a directory called `guides`. In the terminal: `mkdir guides`
9. Move to the directory: `cd guides`
10. Clone the `openliberty/guides-common` repository. This contains common files that all the guides use; you probably won't be editing it so you can just clone the original for your test environment: `git clone https://github.com/OpenLiberty/guides-common.git`

### To speed up the rebuild (optional)
(I've not tried this yet)
It takes almost 40 seconds to build the Jekyll site. The reason for that is because there are a number of optimizations that take place (minification of CSS/JS/HTML). Within the dev environment, those optimizations aren't really necessary, so you can safely turn them off by switching the following values in the `_config.yml` file that is in that same directory as the `guides` directory:

* `assets: compress: css: false`
* `assets: compress: js: false`
* `minify_html: false`

(Just make sure not to deliver these changes to GitHub.) You might need to stop and restart the Docker container to pick up the changes: `docker restart jekyll_site`

## Editing guides (repeat for each guide)

1. On the GitHub.com website, fork the repository of the guide you want to edit:
  1. Log into your GitHub.com account.
  2. Find the repository for the guide (I'm using the REST guide as an example here).
  3. At the top of the page, click the **Fork** button. This creates a copy of the repository in your account. ([Find out more about forks](https://help.github.com/articles/fork-a-repo/).)
  4. Clone the forked repository to your machine. In the terminal: `git clone https://github.com/lauracowen/guide-rest-intro.git` (replace this URL with the URL you get when you click the green **Clone or download** button on the repository's webpage).
    You should now have a directory called `guide-rest-intro` in your current location (`/Users/laura/github/openliberty/openliberty.io/src/main/content/guides`).
2. In the terminal: `cd guide-rest-intro`. This is the guide. The `README.adoc` file contains the guide text.
3. Wait a few seconds then, in your browser, visit `http://0.0.0.0:4000/guides` and the guide should now appear on the page. Click the guide to go its webpage.
4. Make a change to the text in `README.adoc` file (see the [Asciidoctor syntax quick reference](http://asciidoctor.org/docs/asciidoc-syntax-quick-reference/) and [Asciidoctor writer's guide](http://asciidoctor.org/docs/asciidoc-writers-guide/)).
5. Wait a moment then refresh the web browser. Your change should automatically have been rebuilt.

### Publish your changes

When you're happy with how your changes look in the test site, you can create a pull request to push them back to the main GitHub repository.

1. In a terminal in the guide you've been changing (e.g. `/Users/laura/github/openliberty/openliberty.io/src/main/content/guides/guide-rest-intro`), check the changes: `git status`
    The `README.adoc` file should be listed as 'modified'.
2. Add the file to be committed: `git add README.adoc`
3. Commit the file in your local git version control: `git commit` then enter a description (or list) of why you made the changes (the changes themselves can be easily seen; a good commit message describes *why*). If you can't handle the default text editor, instead use the command `git commit -m type_your_commit_message_here` but you can only provide a single line this way.
4. Create a new branch in your account: `git checkout -b branch_name` (where *branch_name* is your initials and a brief name for the branch; e.g. `ljc_fixedtypos`).
5. Push the changes to GitHub: `git push origin ljc_fixedtypos`
    The file is now updated in your fork (copy) of the guide repository on GitHub.com. Click the **Branch** button on the repository page to switch from `master` to your new branch to see the changes.
6. Create a pull request to the guide's repository, e.g. `openliberty/guide-rest-intro`:
  1. On the repository page in *your* account (eg https://github.com/lauracowen/guide-rest-intro), click **New Pull Request**.
  2. Make sure the settings are `base fork: OpenLiberty/guide-rest-intro`, `base: master`, `head fork: lauracowen/guide-rest-intro`, `base: ljc_fixedtypos`.
  3. Check that the correct file and changes are included in the pull request, then enter a description of the changes you've made in the pull request.
  4. Add a reviewer to the pull request.
  5. Submit the pull request.
  6. Optionally, link your pull request to the issue(s) that it resolves. Feel free to create new issues as appropriate.

The reviewer will then be notified to review the changes. They might ask you to make some modifications. If they do, just make your changes locally and go through the `git add`, `git commit`, `git push` steps again (use the same branch). I think the PR is automatically updated to include the changes...[check this]. When the reviewer is happy, they'll merge your changes into the `master` branch of the guide. Next time the guide is built, the changes will be incorporated into the live website at `http://openliberty.io/guides`. And you're done!

