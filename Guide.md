## Settlers Of Catan
Welcome, we are happy to see you here. We request you to read all the guidelines before contributing.

### Tables of contents

* [Prerequisites](#Prerequisites)
* [Project Skeleton](#Project-Skeleton)
* [Setup for development](#setupForDevelopment)

<h4 id="Prerequisites"> Prerequisites </h4>

* Node
* Express
* Cookie-parser
* Mocha 
* Supertest
* Chai 

<h4 id="Project-Skeleton"> Project Skeleton </h4>

```
SoftwareSamurai-settlers/
├─ public/
│  ├─ css/
│  ├─ js/
│  └─ *.html
├─ src/
│  ├─ handlers/
│  └─ models/
├─ bin/
│  └─ setup.sh
├─ lib/
│  └─ config.js
├─ .github/
│  ├─ commit-template
│  ├─ pre-push-hook.sh
│  └─ pre-commit-hook.sh
├─ test/
│  ├─ integration/
│  └─ unit/
├─ templates/
├─ .gitignore
├─ .eslintrc
├─ README.md
├─ package.json
├─ package-lock.json
├─ server.js
└─ config.js
```

<h4 id="setupForDevelopment"> Setup for development </h4>

To contribute to our project, Please proceed as follows.  

1. Clone the repository.
```
> git clone https://github.com/step-batch-7/softwareSamurai-settlers.git
```

2. Run setup file from project root directory
```
> softwareSamurai-settlers$ bin/setup.sh
```

3. To run the application 
```
> softwareSamurai-settlers$ npm start
```
