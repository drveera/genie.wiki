## Rules to follow while creating a new module/method

### Files to create (when adding a method to existing module)

#### inside the method folder
1. {method}.py
2. {method}.snake

#### inside the recipe module folder
1. {method}.json

### Contents of the json file

The json file will be used to prepare the recipes. Here is an example json file for a method named "r2",

```
{
    "_method":"r2",
    "--r1" : "ENTER",
    "--out" : "r2",
    "pipein" : ["r1"],
    "pipe_input" : "--r1",
    "pipe_output_suffix" : "_r1"
}

```

#### Value-pairs that are not part of the method docopt arguments. 

1. `method`- name of the method
2. `pipein` - a list of methods whose output can be input for this method
3. `pipe_input` - parameter that will take the arguments from pipein
4. `pipe_output_suffix` - a list of suffixes that will be created by the method 