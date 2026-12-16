# hello-world
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25293305.svg)](https://doi.org/10.5281/zenodo.25293305)

My first GitHub repository, created during my graduation internship on **Git and GitHub**
(Achraf Bensaid, class CS 2, Hubei University of Technology).

## Table of Contents

- [Description](#description)
- [Installation](#installation)
- [Usage](#usage)
- [Internship weeks](#internship-weeks)
- [Contributing](#contributing)
- [Credits](#credits)
- [License](#license)

## Description

This repository is where I practised the **GitHub flow** from the official GitHub Guides:
creating a repository, working on a branch, committing changes, opening a pull request and merging it.
It also contains small Markdown files that I pushed from the command line.

> "Anything in the main branch is always deployable." - Understanding the GitHub flow

## Installation

Clone the repository with Git:

```bash
git clone https://github.com/bensaidachraf485-cell/hello-world.git
cd hello-world
```

## Usage

Open the files in any text editor, or read them directly on GitHub.
A tiny greeting program used in my notes:

```c
#include <stdio.h>

int main(void)
{
    printf("%s\n", "hello world");
    return 0;
}
```

## Internship weeks

| Week | Dates | Main topics |
| --- | --- | --- |
| 1 | Nov 16 - Nov 22 | Git basics: Pro Git ch. 1, Git-tutorial part 1, installing and configuring Git, init, add, commit, diff, log |
| 2 | Nov 23 - Nov 29 | Branches and remotes: Pro Git ch. 2-3, Git-tutorial part 2, undoing changes, clone and pull, merges, a merge conflict, tags, .gitignore, stash |
| 3 | Nov 30 - Dec 6 | Working together on GitHub: Pro Git ch. 5-6, GitHub flow, Hello World, Git Handbook, Forking Projects, Be Social |
| 4 | Dec 7 - Dec 17 | Project management and publishing: Mastering Issues, Mastering Markdown, Documenting your projects, GitHub Pages, Making Your Code Citable (releases and Zenodo) |

### Progress

- [x] Week 1: Git basics
- [x] Week 2: branches and remotes
- [x] Week 3: GitHub flow, Hello World, Git Handbook, Forking and Be Social guides
- [x] Week 4: Issues, Markdown, Documentation (this README and the wiki), GitHub Pages and Making Your Code Citable guides

~~This README was only two lines long.~~ :tada:

## Contributing

Pull requests are welcome. Please create a branch, commit your change with a clear message
and open a pull request so it can be reviewed before merging.

## Credits

- [GitHub Guides](https://guides.github.com) for the exercises
- *Pro Git* by Scott Chacon and Ben Straub
- *Git Tutorial* by Jae Woo Lee and Stephen A. Edwards

## License

This project is licensed under the [MIT License](LICENSE).
