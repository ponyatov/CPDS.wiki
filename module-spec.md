## module spec

backtick char prefixes [[Sym]]bols which will not be searched in vocabulary, but will be pushed on stack as-is:

```
`CPDS                               `MODULE =
'Copy & Paste Development System'   `TITLE  =
'Dmitry Ponyatov'                   `AUTHOR =
'dponyatov@gmail.com'               `EMAIL  =
```
```
? . ? \ dump VM before and after its stack clean
```
```
WEB \ run web server interface /Flask/
```

![](190924_125800.png)

Here we see the minimal system represented as a homoiconic graph data structure:
* a single [[VM]] with few [[Str]]ing and [[Sym]]bol constants, 
* few executable [[Cmd]] commands (implemented in Python as a carrier language/runtime) 
* and a [[Web]] server node.