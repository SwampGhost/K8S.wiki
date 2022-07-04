# Using `sed`
- sed = string editor 
- What is it? Quickly "find and replace" all strings in a file or set of files with a new string
- Use Case 1: Update yaml files from one namespace to another for simlar application 
- Use Case 2: Update config files for multiple hosts with one file 

## Syntax w/ Example 
``bash 
Syntax: sed 's/oldStr/NewStr/g' ./<fileToChange> > ./<outputFile>
Example: sed 's/rgstr/registry/g' ./registry-install.yaml > ./reg-ins-v01.yaml
```

