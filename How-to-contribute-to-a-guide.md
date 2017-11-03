How to clone, edit, test, and publish changes to guides.

An [Open Liberty guide](https://openliberty.io/guides/) lives in its own GitHub repository (e.g. the [Creating a RESTful web service guide](https://openliberty.io/guides/rest-intro.html) lives in the [openliberty/guide-rest-intro](https://github.com/OpenLiberty/guide-rest-intro) repository). In the repository is the text of the guide (in the README.adoc) and the sample code (in the `start` and `finish` directories).


1. Install Docker
1. `git clone git clone https://github.com/OpenLiberty/openliberty.io` to, say, `/Users/laura/github/openliberty/`
2. `cd openliberty.io/src/main/content`
3. `docker build --tag jekyll .` [TODO: Add Dockerfile to openliberty.io repo?]
4. `docker run --name jekyll_site -it -d -p 4000:4000 -v /Users/laura/github/openliberty/openliberty.io/src/main/content:/home/jekyll jekyll`
5. `http://0.0.0.0:4000`
6. 





## Testing changes

It goes without saying really that if you make a change to the sample code in a guide, you must test it. The same principle applies to making changes to the guide text. The code and the text are tightly integrated so changes to the code might require changes in the text, even if you didn't intend to update the text.