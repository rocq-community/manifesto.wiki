# Generating and deploying coqdoc HTML documentation

This is a short tutorial on how to continuously generate and deploy HTML documentation for a Coq project by leveraging the [coqdoc](https://coq.inria.fr/refman/practical-tools/utilities.html#documenting-coq-files-with-coqdoc) tool, [GitHub Pages](https://pages.github.com), and [CoqdocJS](https://github.com/palmskog/coqdocjs) scripts adapted for coq-community.

The idea is that the source HTML files produced by coqdoc, which are deployed to GitHub's servers along with custom pages, live in the `docs` directory of a project's GitHub repository. Since HTML is not particularly compact, maintainers may choose to only update the HTML files when a new project version is released.

## Cloning CoqdocJS
The files in CoqdocJS are meant to be copied into other repositories. Here, we assume the CoqdocJS repository is cloned from the directory above the project's repository directory:
```
git clone https://github.com/palmskog/coqdocjs.git
```

## Adding Makefile tasks
We assume a delegating top-level Makefile using `coq_makefile` as described [here](https://github.com/coq-community/manifesto/wiki/Project-build-scripts).

Go to the repository and copy the CoqdocJS file [`Makefile.coq.local`](https://github.com/palmskog/coqdocjs/blob/coq-community/Makefile.coq.local) :
```
cp ../coqdocjs/Makefile.coq.local .
```
If you already have a `Makefile.coq.local`, you will have to manually merge it with the contents of the file from CoqdocJS.

## Adding scripts and index HTML file
Copy the `resources` directory from CoqdocJS into your project:
```
cp -r ../coqdocjs/resources .
```
Then, either edit `resources/index.md` manually to fit your project, or generate it from YAML metadata using the corresponding mustache [template](https://github.com/coq-community/templates/blob/master/index.md.mustache):
```
mustache meta.yml ../templates/index.md.mustache > resources/index.md
```
When `index.md` is as required, generate the corresponding `index.html` using pandoc:
```
make resources/index.html
```
Finally, commit all new files to your repo.

## Generating and deploying HTML
We assume all deployed HTML lives in the `docs` directory. The contents is generated as follows:
```
make docs
```
Then, commit and push all files in the `docs` directory. Finally, enable GitHub Pages for the `docs` directory for your GitHub project (under Settings on GitHub).

## Example project

For an example repository following the above conventions, see the [Huffman](https://github.com/coq-community/huffman) project, and in particular its deployed [website](https://coq-community.github.io/huffman/) and coqdoc [documentation](https://coq-community.github.io/huffman/toc.html).