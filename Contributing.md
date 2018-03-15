# Overview

We welcome and appreciate contributions to this documentation. Please read this guide to  make the process as easy as possible.

# Contents

* [Guidelines](#guidelines)
* [Github-Wiki-Tips](#github-wiki-tips)

# Guidelines 

We welcome and appreciate contributions to this documentation, which may be made via [Github pull requests](https://help.github.com/articles/about-pull-requests/). Pull requests are more likely to be accepted if meet the following requirements.

* Written in [markdown](https://guides.github.com/features/mastering-markdown/)
* Written in British English
* Correct spelling and grammar
* Concise
* Every page must have an _Overview_ section, with a brief summary of what the contents is about and, to aid navigation, a _Contents_ section with a list of anchors (links within the page) to each main section. 
* Original content. A completely uninfluenced approach is favoured over replicating the content of other similar projects. 
* Images must be the correct size. Imagemagick can be used to quickly resize by width: `convert -resize [desired width] input.jpg output.jpg` 
* Images must be embedded using the markdown syntax, `![LitecoinCash Logo](assets/LitecoinCash-logo.png)`. This also works for gifs.

# Github Wiki Tips

* All filenames must be unique, even when they're in different folders.
* There is no need to specify a subfolder in a URL; simply use the unique filename. See [this repository](https://github.com/tajmone/github-tests) for examples.
* Link to filenames containing spaces by replacing the spaces with hyphens.
* Anchors (links within a page) are automatically created for each heading, with the `id` converted to lowercase, spaces replaced with hyphens and non-alphanumeric characters stripped. For example, the title **Configuration File (litecoincash.conf)** will have an id of `#configuration-file-litecoincashconf` 
* There is no need to include the '.md' extension when linking to files.

`