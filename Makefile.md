# Introduction #

Add your content here.

# functions #

```
 $(function arguments)
```
https://www.gnu.org/software/make/manual/html_node/Functions.html#Functions

# Text-Functions #
```
$(subst from,to,text)
```
https://www.gnu.org/software/make/manual/html_node/Text-Functions.html#Text-Functions

# foreach #

```
$(foreach var,list,text)
dirs := a b c d
files := $(foreach dir,$(dirs),$(wildcard $(dir)/*))
```

https://www.gnu.org/software/make/manual/html_node/Foreach-Function.html