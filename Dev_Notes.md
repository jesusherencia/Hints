# Dev Notes

## For refactoring over migration, security fixes, etc by applying existing recipes, we can use Openrewrite (https://docs.openrewrite.org/)

## For inspection, modification, enhance of java applications behavior we can use Java Telemetry API and java agents:

Instrumentation in Java refers to the ability to modify, enhance, and inspect the behavior of Java applications at runtime. 
It provides a dynamic mechanism to transform the bytecode of classes as they are loaded into the Java Virtual Machine (JVM). 
By utilizing the Instrumentation API, developers can intercept, modify, and analyze the bytecode to add functionality or gain insights into application behavior.

## For dependency analysis we can use jdeps:

Show command options:

> jdeps

Example (generate package and classes dependencies):

> jdeps --dot-output <dot_path_file> -verbose:class -R --regex '<regex>' <directory or jar file to be examined>

> jdeps --dot-output out/jdeps -verbose:class -R --regex 'com.\test.\..*' .\target\classes\

Then use graphviz (VS Code) to visualize files.

## When we want to create environment variables in linux through a bash file, we must execute the file with the source command

Ex:
> source env_vars.sh

## When declaring abstract methods in python, better fill it with "raise NotImplementedError" instead of "pass", as instantiation of the abstract class is possible (to confirm)

## In python, in order to enforce type checking use "typeguard" library

Ex:
```python
from typeguard import typechecked
...
   @typechecked
   def method_to_be_type_checked(param1: str, param2: float, param3: Type1):
```

## Useful Docker commands

- To build an image from a Dockerfile

  > docker build -t <image_name> .

  Where <image_name> should be replaced by a value.

- To run a container from an image

  > docker run -d --name <container_name> -v <host_dir>:<container_dir> -p <host_port>:<container_port> <image_name>

  -d : run in detached mode  
  -v : add volume linking a host directory to a container one  
  *To use current directory as a value, os-related specific values are used for <host_dir>:  
  cmd: %cd%  
  powershell: ${PWD}  
  linux: $(pwd)*  
  -p : link a host port to a container one  
  Notes:  
  -v & -p can be used more than once within the same command  

## Useful Docker file configurations

- To keep the container alive if no other process keeps running the container :
```
...
ENTRYPOINT ["tail", "-f", "/dev/null"]
```

## Useful Git commands

- To set config values valuable only in a local repository, use --local instead of --global (local by default) :

  > git config --local user.email "test@test.com"
  
  > git config --local user.name "name"

  The value should not be empty, if empty value no modification is done.

- To push a new local branch to remote for the first time (aka: without tracking upstream) :

  > git push --set-upstream origin <remote_branch_path_name>

- To set an alias for a git command :

  > git config --global alias.co checkout

  Ex :

  > git co <branch_name>

- Git rebase onto :
  Let's say there is a main branch, a feature1 branch and I open a feature2 branch from feature1.
  Then feature1 is merged onto branch, what I need to do is to rebase feature2 onto master.
  For that a git rebase --onto is needed.

  > git rebase --onto master feature1

  For this to work the active branch should be feature2, if not we need to add a third argument to the command, in this case we add "feature2".

## In Python, in order to run a module(sub-module) from app root folder while using absolute imports in module files, use "-m' option

> python3 -m <module_path>

Examples 'module-path':
- webapp (webapp.py)
- web.app (web/app.py)

## In Python, to create package namespaces in order to be used as imports

Having a project folder structure:

```
project_folder
├── com/package1
│   ├── subcpackage1
│       ├── module1.py
│   ├── subcpackage2
│       ├── module2.py
├── com/package2
│   ├── main.py
```

And adding package folders to PYTHONPATH environment variable

> export PYTHONPATH=$PYTHONPATH:<project_folder>/com/package1:<project_folder>/com/package2

We can import subpackages from any other module as they are already present in path.

```python
import subpackage1.module1
from subpackage2 import module2
...
```

## In Angular, update input value using DOM and update model

If we update an input by using DOM (input.value = 'test'), the angular would not listen and model would not be updated.
In order to trigger the model we need to dispatch an event.

```javascript
updateInput(inputElement: HTMLInputElement) {
  inputElement.value = 'Updated!';
  // Dispatch input event to trigger Angular's ngModel update
  inputElement.dispatchEvent(new Event('input'));
}
```

## Use a mail dev server

Docker :
> docker run -d -p 1025:1025 -p 8025:8025 mailhog/mailhog

Docker compose :
```
services:
  mailhog:
    image: mailhog/mailhog:latest
    restart: always
    ports:
      - 1025:1025
      - 8025:8025
```

Windows Powershell test :
> Send-MailMessage -To “recipient@test.com” -From “sender@test.com” -Subject "Test email" -SmtpServer “localhost” -Port 1025

## In linux verify CRLF lines

In linux sometimes is necessary to be sure that a file doesn't contains windows CRLF lines, this is important specially for script files:
To verify if a file contains CRLF, use this commnand:
   > file <file_path>

To fix it we can run the following command:
   > sed -i 's/\r//' <file_path>
