## SEA Help Manual

Creating a basic program

* Create a new file. Name it `hello.sea`.  
* Add this code to `hello.sea`:  
```
#term

term.log: Hello-world!
```
Output:
```
Hello world!
```

> _What's happening here?_  
> _The `#term` command is including the `term` library._  
> _The `term.log` command outputs any text after the `:` symbol. The syntax looks like this: `term.log: <text>`_    