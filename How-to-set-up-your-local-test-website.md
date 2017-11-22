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
11. When you [fork and clone another guide that you want to edit](https://github.com/OpenLiberty/guides-common/wiki/Making-changes-to-published-guides), the new guide should be automatically picked up and added to the website:

  1. After cloning the guide, wait a few seconds then, in your browser, visit `http://localhost:4000/guides` and the guide should now appear on the page. Click the guide to go its webpage.
  2. Make a change to the text in `README.adoc` file.
  3. Wait a moment then refresh the web browser. Your change should automatically have been rebuilt and displayed in your local test website.

### To speed up the rebuild (optional)
(I've not tried this yet)
It takes almost 40 seconds to build the Jekyll site. The reason for that is because there are a number of optimizations that take place (minification of CSS/JS/HTML). Within the dev environment, those optimizations aren't really necessary, so you can safely turn them off by switching the following values in the `_config.yml` file that is in that same directory as the `guides` directory:

* `assets: compress: css: false`
* `assets: compress: js: false`
* `minify_html: false`

(Just make sure not to deliver these changes to GitHub.) You might need to stop and restart the Docker container to pick up the changes: `docker restart jekyll_site`

