How to clone, edit, test, and publish changes to guides.

An [Open Liberty guide](https://openliberty.io/guides/) lives in its own GitHub repository (e.g. the [Creating a RESTful web service guide](https://openliberty.io/guides/rest-intro.html) lives in the [openliberty/guide-rest-intro](https://github.com/OpenLiberty/guide-rest-intro) repository). In the repository is the text of the guide (in the README.adoc) and the sample code (in the `start` and `finish` directories).


1. Install Docker
1. Create a directory to work in. For example, I'm working `/Users/laura/github/openliberty/` so substitute your directory path when you see that in the examples below.
2. In a terminal, move to the directory you just created: `git clone git clone https://github.com/OpenLiberty/openliberty.io`
2. In the terminal: `cd openliberty.io/src/main/content`
3. In the terminal `docker build --tag jekyll .` [TODO: Add Dockerfile to openliberty.io repo? In the meantime, I guess run `https://hub.docker.com/r/lauracowen/jekyll/` from that location?]
4. `docker run --name jekyll_site -it -d -p 4000:4000 -v /Users/laura/github/openliberty/openliberty.io/src/main/content:/home/jekyll jekyll`
5. In a web browser: `http://0.0.0.0:4000` can see the Open Liberty website running on your local machine in Docker. If you navigate to the Guides section of the site, there are no guides. That's because the guides live in separate git repositories and you haven't cloned them yet. We'll deal with that next...

## Editing guides





6. Clone the repository of the guide you want to edit; for example: `git clone https://github.com/OpenLiberty/guide-rest-intro.git`



