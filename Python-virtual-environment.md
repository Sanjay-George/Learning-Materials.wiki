### Why?
* Isolate python dependencies for a project from other projects and globally installed packages
* Run multiple versions of Python without any conflicts

### How?
1. `pip install virtualenv`
2. `python3 -m venv env` for creating the environment with name `env`. Incase of any error, run the command mentioned in the error msg
3. `source env/bin/activate` to activate the environment. `env` is the name of the environment given in previous command
4. `deactivate` to deactivate current environment.