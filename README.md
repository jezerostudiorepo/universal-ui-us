


# Universal UI / Universal UserScript (UUI/S)



## Universal UI (UUI)



### Overview.

Universal UI (UUI) is a project on the theme of "a single UI for everything". Pushed to the extreme.

Fancy Pop-Dark theme, high contrasts and vivid color gradients, modern font look and layout. Square corners, it looks like Metro except tiles are all with colorful subtle gradients.



### Shape

A 4 panels screen:

- **Project View**, a Collection explorer,
- **Collection View**, a set of value tiles,
- **Work Space**, a pair of panels, horizontally or vertically stacked, switchable:
    - **Editor Panel**,
    - **Terminal Panel**.



### Analogies

- Project View:
    - in an IDE, the project files and folders,
    - in a mail client, the email folders,
    - in a file explorer, the folder panel,
    - in a 2D world (or 3D), it's a set of rooms / boxes, that you can enter, and that can contain other room-boxes.
- Collection View:
    - in an IDE, no equivalent (mixed with project view),
    - in a mail client, the list of emails,
    - in a file explorer, the main files view,
    - in a 2D world (or 3D), It's the set of objects present inside the current Collection.
- Work Space:
    - in an IDE, the editor and terminal,
    - in a mail client, the reading or writing zone,
    - in a file explorer, no equivalent.
    - in a 2D world (or 3D), a scene editor with the selected object(s).



### Uniformity

Every split is H/V switchable, and L/R or U/D switchable. So on each of the 3 split lines, there are 2 buttons for this.

Then the screen is:

- **Screen Split**: 
    - **Navigation Split**:
        - Project View,
        - Collection View,
    - **Action Split**:
        - Editor Panel,
        - Terminal Panel.

The Project View is a Collection explorer panel, showing the directed graph of all the Collections in the database. Collections can be selected and manipulated.

The Collection View shows the content of the Collection currently selected in the Project View. It is a configurable and persistent layout panel, showing tiles that can be ordered, filtered, resized, moved, etc. (think masonryjs)

Each Collection corresponds to an editor-terminal workspace session on a script file. The script contains exported values that the tiles typically display and update in realtime.



### Project View

The project explorer is an evolution of a treeview, from a tree to a graph.

In a typical treeview, below a parent, we can represent all the children. In this explorer, you have all its children below the current node, and all its parents above it. You just click on a parent or a child to make it the new current node. Then you have the typical previous / next / home navigation buttons.

It's a mirror treeview: any node can be developed or reduced. Parent nodes show their own parents (above themselves), and child nodes their own children (below themselves).

```
list of parent nodes...
[ Current Node ]
list of child nodes...

[prev] [next] [home]
```



## Universal UserScript (UUS)



### Collection-based programming

The paradigm is Collection-based programming.

It's a bit like stack-based programming, but with a data-set instead of a data-stack. Mathematically, a UUS function is a set (a collection) of UUS functions.

UUS comes equiped with:
- "Literal value" functions (conceptually, "2.5" is a function that returns the float value 2.5),
- Boolean and math operators,
- Collection manipulation functions (union, intersection, .),
- ...etc.

The body of a function is a simple collection, so if you want to modify its behavior, all you have to do is add N other functions to, or remove N from, its body.

The relationship between a collection and its members is not transitive.

A function is a collection of functions, which means that there's no difference between a sum and a filter: in both case, you get a return value.

The thing is, with this paradigm, no matter how many operators you throw in a collection, the result will always be another collection, even if there's only one operator.

Say, for example, that you have [| 4 5 + * ] at once, then the result value would be [|9 20] because each operator gathered operands and produced its own result.

It can be seen as a variant of the "quantum multi-state" feeling we have when looking at a bound lvar, and all its possibilities. Same vibe: it's every value, right here, all at once.



### Wrapping one's head around it

Stack-based languages, like Forth, Factor, or Joy, could be presented like languages where functions "take 1 old stack as input, and return 1 new stack as output".

In this runtime, on the other hand, it would be functions "take 1 old collection as input, and return 1 new collection as output".

Functions are actually stateless, which is why the only way for them to have a meaning, is to modify the environment in which they exist: the collection they become a member of when they are "called".

**Remember:** "function" is my fancy word for "collection", which is my fancy word for "pair of sets".



### First steps

This is an empty collection.

```
[|]
```

It has 2 halves:
- left: the "meta" part of the collection,
- right: the "data" part containing its members,

Both the meta and data parts of a collection are space-separated values.

```
[ some meta here | a1 a2 a3 a4 ]
```

When programming with UUS, you put all your operands and an operator (or two!) in the same bag, you shake, and get a result. 

The initial environment is an empty collection, of course.

```
[|]
Ready
> 1 2
[| 1 2 ]
Ready
> [| 3 ]
[| 1 2 3 ]
Ready
> +
[| 6 ]
Ready
> 10 20
[| 6 10 20 ]
Ready
> 30 + 40 50
[| 66 40 50 ]
Ready
>
```

For a sum, we don't care which operand is which, but most of the time we need to identify our arguments exactly.

Instead of giving a function its arguments when we call it, we see that the arguments are already in the environment. All we need to do is make them clearly visible.

For example, this wouldn't work:

```
[|]
Ready
> [|draft.md] [|uui-uus.md] rename-file
```

But this would:

```
[|]
Ready
> [old-name|draft.md] [new-name|uui-uus.md] rename-file
```

Because now, rename-file is able to pick 2 strings, just as it needs.

How exactly a function decides to select its arguments is entirely up to it, but sometimes simply tagging it is enough.

It's always the same: you have a collection, you add things to it. Then at some point you decide to execute it. Here, at the REPL, it gets executed when you hit Enter or click Send.

Otherwise, in a script file, anything and everything is a collection.

```
\
    do
    \ define \3 value/ \slot a/ /
    \ \b slot/ define \value 4/ /
/
```

That would look like s-expressions, except here we don't care about the order.





[do|

    [|
        [slot| a ]
        [value| 3 ]
        [define|]
    ]

    [|
        [slot| b ]
        [value| 4 ]
        [define|]
    ]

    [|
        ...then a bit of math
    ]
]




<collection> := "[" <meta-part> "|" <data-part> "]"

<meta-part> := { <member> }
<data-part> := { <member> }

<member> := <collection> | <literal-function> | <built-in-function>



```md

# Math library

pi: 3.14

factorial1: conditional-jump [cond| dup 0 > ] [then| dup 1 - factorial ] [else| 1 ]

factorial2: conditional [cond| > [greater| dup ] [than| 0 ] ] [then| blah bla bl b dup 1 - factorial ] [else| 1 ]



original list:
- item 1
- item 2
- item 3

original fieldset:
key A = 4
key B = 5
key C = 6

```



```

program        = { collection } ;

collection     = "#", members, ":", members, "." ;
members        = { member } ;
member         = collection | number | identifier ;

number         = [ "-" ], digit, { digit },
                 [ ".", digit, { digit } ] ;
digit          = "0" | "1" | "2" | "3" | "4"
               | "5" | "6" | "7" | "8" | "9" ;

identifier     = identifier-char, { identifier-char } ;
identifier-char = letter | digit | "_" | "-" | "+" | "*" | "/" | ">" ;
letter         = "A" | ... | "Z" | "a" | ... | "z" ;

```



Imagine that `#` means "meta" and `:` means "data".

We'd still need an ending character.



```

{
    assign
    # key: factorial.
    # value:
        # if: input [gt|0].
        # then: input [*| factorial [| input [-|1] ] ].
        # else: 1.
    .
}

```



```
#: rename-file [new-name|"uuis.md"] [old-name|"draft.md"].

[|
    # new-name : "uuis.md".
    # old-name mandatory : "draft.md".
    # do : rename-file.
]

```


**New syntax**

```
    { 2 4 6 8 + }

    [| 2 4 6 8 + ]

    #: 2 4 6 8 + .

    #{ 2 4 6 8 + }
```




```

{
    define 'factorial
    {
        { define 'n input }
        { n { < 2 } }
        {
            if true { output 1 }
        }
        {
            if false
            { output { * n { factorial { + n -1 } } } }
        }
    }
}

```

The quote is new, it lets the author write an "identifier" literal.

The `input` is supposed to be fetching a sibling of the containing collection, in this case, the argument to `factorial`: the other thing in the same collection as factorial.

The `<` operator expects a number as sibling. It takes this number to produce a variant of itself that tests this value precisely. This variant is injected in the parent container (the parent of the one where `<` is).

So now we have `input` and the `< 2` function in the same collection. `< 2` reacts immediately by producing either `true` or `false`, again in the parent container (the body of factorial, this time).

The execution model is to run in cycle until everything has been resolved. At first, sometimes only a few collections are ready to process, but as the cycles pass, more and more collections will be unlocked thanks to the resolved ones.
