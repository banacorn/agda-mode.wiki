# List of Agda - Emacs interactions

## Input

### load

```haskell
IOTCM "{{filepath}}" NonInteractive Indirect (Cmd_load "{{filepath}}" ["./", "{{includeDir}}"])
```
* **filepath**: path of the file
* **includeDir**: path of included directories

### give

```haskell
IOTCM "{{filepath}}" NonInteractive Indirect (Cmd_give {{goalIndex}} (Range [Interval (Pn (Just (mkAbsolute  "{{filepath}}")) {{startCharIndex}} {{startRow}} {{startColumn}})(Pn (Just (mkAbsolute "{{filepath}}")) {{endCharIndex}} {{endRow}} {{endColumn}})]) "{{content}}" )
```
* **filepath**: path of the file
* **goalIndex**: index of the goal
* **startCharIndex**: character index of the starting position
* **startRow**: row of the starting position
* **startColumn**: column of the starting position
* **endCharIndex**: character index of the ending position
* **endRow**: row of the ending position
* **endColumn**: column of the ending position
* **content**: contents you wanna give

### refine

```haskell
IOTCM "{{filepath}}" NonInteractive Indirect (Cmd_refine_or_intro False {{goalIndex}} (Range [Interval (Pn (Just (mkAbsolute  "{{filepath}}")) {{startCharIndex}} {{startRow}} {{startColumn}})(Pn (Just (mkAbsolute "{{filepath}}")) {{endCharIndex}} {{endRow}} {{endColumn}})]) "{{content}}" )
```
* **filepath**: path of the file
* **goalIndex**: index of the goal
* **startCharIndex**: character index of the starting position
* **startRow**: row of the starting position
* **startColumn**: column of the starting position
* **endCharIndex**: character index of the ending position
* **endRow**: row of the ending position
* **endColumn**: column of the ending position
* **content**: contents you wanna refine

### auto

```haskell
IOTCM "{{filepath}}" NonInteractive Indirect (Cmd_auto {{goalIndex}} (Range [Interval (Pn (Just (mkAbsolute  "{{filepath}}")) {{startCharIndex}} {{startRow}} {{startColumn}})(Pn (Just (mkAbsolute "{{filepath}}")) {{endCharIndex}} {{endRow}} {{endColumn}})]) "{{content}}" )
```
* **filepath**: path of the file
* **goalIndex**: index of the goal
* **startCharIndex**: character index of the starting position
* **startRow**: row of the starting position
* **startColumn**: column of the starting position
* **endCharIndex**: character index of the ending position
* **endRow**: row of the ending position
* **endColumn**: column of the ending position
* **content**: contents currently in the goal

### case

```haskell
IOTCM "{{filepath}}" NonInteractive Indirect (Cmd_make_case {{goalIndex}} (Range [Interval (Pn (Just (mkAbsolute  "{{filepath}}")) {{startCharIndex}} {{startRow}} {{startColumn}})(Pn (Just (mkAbsolute "{{filepath}}")) {{endCharIndex}} {{endRow}} {{endColumn}})]) "{{content}}" )
```
* **filepath**: path of the file
* **goalIndex**: index of the goal
* **startCharIndex**: character index of the starting position
* **startRow**: row of the starting position
* **startColumn**: column of the starting position
* **endCharIndex**: character index of the ending position
* **endRow**: row of the ending position
* **endColumn**: column of the ending position
* **content**: terms you wanna split

### goal type

```haskell
IOTCM "{{filepath}}" NonInteractive Indirect ( Cmd_goal_type Simplified {{goalIndex}} noRange "" )
```
* **filepath**: path of the file
* **goalIndex**: index of the goal

### context

```haskell
IOTCM "{{filepath}}" NonInteractive Indirect ( Cmd_context Simplified {{goalIndex}} noRange "" )
```
* **filepath**: path of the file
* **goalIndex**: index of the goal

### goal type and context

```haskell
IOTCM "{{filepath}}" NonInteractive Indirect ( Cmd_goal_type_context Simplified {{goalIndex}} noRange "" )
```
* **filepath**: path of the file
* **goalIndex**: index of the goal

### goal type and inferred type

```haskell
IOTCM "{{filepath}}" NonInteractive Indirect ( Cmd_goal_type_context_infer Simplified {{goalIndex}} noRange "{{content}}" )
```
* **filepath**: path of the file
* **goalIndex**: index of the goal
* **content**: content you wanna infer

## Output

Most of the outputs from Agda look like this:

```lisp
(agda2-status-action "")
(agda2-info-action "*Type-checking*" "" nil)
(agda2-highlight-clear)
(agda2-info-action "*Type-checking*" "Checking SomeModule (/path/to/SomeModule.agda).\n" t)
(agda2-highlight-load-and-delete-action "/var/folders/wy/2tlbwjxn2wn9_lqjp8m327280000gn/T/agda2-mode90891")
(agda2-info-action "*Type-checking*" "Finished SomeModule.\n" t)
(agda2-status-action "Checked")
(agda2-info-action "*All Goals*" "?0 : SomeType\n" nil)
((last . 1) . (agda2-goals-action '(0)))
```

And there're some stuffs we might be interested in.

* `agda2-status-action`: most of them are just empty strings, not so insightful.
* `agda2-info-action`: the texts you would see on the panel, **it's for human**.
* `agda2-give-action`: comes with **a goal index** and **some contents Agda gave**
* `agda2-goals-action`: comes with **a list of indices of goals**
* `agda2-goto`: comes with **a filepath** and **a character index** which indicates where you should go to.
* `agda2-make-case-action`: comes with **a list of strings** you should rewrite with.