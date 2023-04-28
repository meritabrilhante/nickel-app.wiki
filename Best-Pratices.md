## Welcome to the Nickel App wiki!


This is a project developed as a final assignment by the students Rita Brilhante and Pedro Henrique Leal for their undergraduate degree in Technology in Internet Systems at the Federal Institute of Brasília.

The idea is for this project to become an open-source project open to the academic community of the institution and external contributions. Within this purpose, to facilitate the learning curve, organization, and maintenance of the code, here are some of our best practices:


### 🎨 Code styling:

* Always in English;
* Organize code imports alphabetically;
* Add top-level comments describing what the component/code does;
* Add documentation to front-end components describing the properties and their uses;
* Respect the 120 columns margin;
* Avoid functions with more than 10 lines and that have multiple responsibilities;
* Avoid using ternaries in cases with more than one line;
* Give clear and specific names for functions/variables;
* Use camelCase within code files and dash-case for folder names;
* Leave blank lines to group items that make sense togethe;
* Always leave a blank line at the end of the file;


## 🔎 Code Review:

By default, our branches are versioned to avoid injection of unvalidated code. To merge them, at least one pull request approval is required. As we believe that code review is also a learning process and a way to give and receive feedback on the quality of the code, we strive to follow the practices indicated in this manual:

* https://conventionalcomments.org/


## 🔒 Versioning

We have two main branches guiding the project: Master and Development.

### MASTER BRANCH

* The most stable version of the application is being used in the production environment. Pushes are not allowed unless it is a HOTFIX.

### DEVELOPMENT BRANCH

* The most updated version of the application is being used in tests and development.


## 🛠 Flow

* New working branches should be created from DEVELOPMENT;
* Commits should be clear and objective;
* Pushes should be made from the local branch to DEVELOPMENT;
* After approval and merge, the working branch should be DELETED;

### Prefixes branch naming rules:

**Branch naming structure**:

`nature/card-number- description-of-work`

ex.: `feature/0000-creation-of-user-model`

`feature/`

Developing new features and application requirements;

`chore/`

Adjustments, improvements, and maintenance of the application.

`bugfix/`

Fixing bugs and malfunctioning of the application.

`review/`

Fixing issues and malfunctions indicated in tests.

`hotfix/`

Runtime adjustments, the only exception that allows branches to be merged directly into production, but should be used only in extreme cases.

`devops/`

General infrastructure adjustments, deployments, and maintenance.










































































































