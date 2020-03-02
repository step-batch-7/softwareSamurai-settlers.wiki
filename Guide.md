## Settlers Of Catan
Welcome, we are happy to see you here. We request you to read all the guidelines before contributing.

### Prerequisites :
* Node
* Express
* Cookie-parser
* Mocha 
* Supertest
* Chai 

### Project skeleton : 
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
└─ config.js
```

### Setup for development :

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
