## Rules to follow while creating a new module/method

### Files to create (when adding a method to existing module)

#### inside the method folder
1. {method}.py
2. {method}.snake

#### inside the recipe module folder
1. {method}.json

### Contents of the json file

The json file will be used to prepare the recipes. Here is an example json file for a method named "r1",

```
{
    "_method":"r2",
    "--r1" : "ENTER",
    "--out" : "r2",
    "pipein" : ["r1"],
    "pipe_input" : "--r1",
    "pipe_output" : "_r1"
}

```