# 1. Python Tips for DS 
https://www.linkedin.com/learning/more-python-tips-tricks-and-techniques-for-data-science/essentials-of-numpy-arrays?u=26888682
### Chap 1 - Access methods and documentation
`help(function_name/obj_name)`
`function_name/obj_name?`
use TAB to autocomplete function name or object methods
### Chap 2 - Errors and Debugging
magic commands: line %; cell %%;
`* %run a.py # run script; can load the objects / functions`
`* %load # show details of only functions defined in python`
`* %magic # show info of magic functions`
`* %Ismagic # all magic commands`
`* %xmode # how much traceback we want to see # options: #plain; #context; #verbose`
`* %debug # interactive debugging; 'q' to quit`
`* %pdb on # launch debugger every time`
### Chap 3 - Code profiling and timing
`* %time [command] # execution time `
`* %timeit [command] # repeated execution`
`* %prun # run code with a profiler / full profile`