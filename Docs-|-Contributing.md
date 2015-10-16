## Contributing to Wat Docs

You've come to the right place!

There are three major ways to contribute documents:

#### Auto docs

If a software library, platform or language has its API documentation available on the web in [markdown](https://daringfireball.net/projects/markdown/), automatic document sets can be generated. It takes less than 5 minutes to add a library!

[Learn how to add auto docs]().

#### Manual docs

If a language, platform or library's API docs are not available in markdown format, you can manually generate document sets for Wat. This needs to be maintained by the community, so preferably create these for sufficiently large libraries that will be kept up to date, such as Javascript, CSS or lodash. 

[Learn how to add manual docs]().

#### Docset generators

Wat supports extensions called docset generators, for building Wat auto docs from various sources. Markdown is currently the only available generator, however the next two most important generators I am trying to develop are for GoDocs and HTML pages.

Want to help make a generator, ping me on Github, [Email me](mailto:threedeecee@gmail.com) or join the [Gitter channel](https://gitter.im/dthree/wat?utm_source=badge&utm_medium=badge&utm_campaign=pr-badge).


Wat is aiming to become a reliable, central source for API and usage snippits for all major libraries across all languages. Your contributions help make that happen and are very welcome.

#### Step 1: Fork

Fork the project [on GitHub](https://github.com/dthree/wat).

```text
$ git clone git@github.com:username/wat.git
$ cd wat
$ git remote add upstream git://github.com/dthree/wat.git
```

#### Step 2: Adding / editing content

Add your content! Ensure you follow the [editing guidelines](https://github.com/dthree/wat/blob/master/editing.md).

#### Step 3: Rebuild

Wat uses an index file that keeps data on all of its documents. When you have finished editing and are ready to push your changes, you'll need to rebuild the index.

```bash
$ npm install -g gulp
$ gulp index
```
This action will also "lint" all of the document content and ensure it meets standards. Correct anything it notes and run `gulp` again until it passes.

#### Step 4: Commit

Make sure git knows your name and email address:

```text
$ git config --global user.name "Jhonny Octocat"
$ git config --global user.email "joctocat@gmail.com"
```

```
$ git add .
$ git commit -m "added mocha docs"
```
#### Step 5: Push

```text
git push
```

Go to your fork on Github. Click the 'Pull Request' button and fill out the form.

#### Step 6: Show off your docs

[![Wat: Documented](https://img.shields.io/badge/wat-documented-blue.svg)](https://github.com/dthree/wat)

Made your project more accessible by contributing to Wat? 

Show it off by copying the badge below into your README.md.

```
[![Wat: Documented](https://img.shields.io/badge/wat-documented-blue.svg)](https://github.com/dthree/wat)
```
