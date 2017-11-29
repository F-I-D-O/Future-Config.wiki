# Simple data type properties

## Integer
`some_int: 695`

## Float
`float: 4.19`

## String
`nice_string: 'String'`

## Boolean
`bool: true` or `bool: false`

# Objects and arrays
## Object

    object: 
    {
        integer: 1
        another_integer: 5
        string: 'string'
        ...
    }
## Array

    array:
    [
        1
        48
    ]

Be aware that arrays have to be homogenous ie, they have to contain only one data type

## Array and Object composition
Arrays and object can be composed. You can put an array inside an object:

    object: 
    {
        integer: 1
        another_integer: 5
        string: 'string'
        array:
        [
            2
            3
            5
        ]
    }

Or you can put an object inside an array:

    zoo:
    [
        {
            legs: 2
            tail: false
        }
        {
            legs: 4
            tail: true
        }
    ]

# References
All properties can be referenced using `$`.

    var: true
    second_var: $var

You can concatenate strings and references:

    right: "right"
    left: "left"
    all: $left + " middle " + $right

Properties can be referenced from anywhere in the config file:

    root_dir: "~/experiment"
    image_dir: $root_dir + "/img"
    new_experiment:
    {
        duration: 2000
        dir: $root_dir + "/new_experiment"
    }

When you want to reference variables inside object, use `.`:

    root_dir: "~/experiment"
    image_dir: $root_dir + "/img"
    new_experiment:
    {
        duration: 2000
        dir: $root_dir + "/new_experiment"
        maps:
        {
             map_1: $new_experiment.dir + "/map1"
             map_2: $new_experiment.dir + "/map2"
        }
    }


