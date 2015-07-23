# Conversations between Agda & agda-mode

## To `agda`

This is what a message to `agda` looks like:
```haskell
IOTCM "/some/path/to/file.agda" NonInteractive Indirect ( Cmd_load_highlighting_info "/some/path/to/file.agda" )
```

It's basically just a value of some datatype in Haskell, which could be best described with  datatype declarations (for exact definitions, visit the source as attached)

#### IOTCM: [source](https://github.com/agda/agda/blob/0716021c904186ca806a34fe110ae0fca4a3dd70/src/full/Agda/Interaction/InteractionTop.hs#L411)
```haskell
data = IOTCM
        FilePath
        HighlightingLevel
        HighlightingMethod
        Interaction
```

#### HighlightingLevel: [source](https://github.com/agda/agda/blob/e392d2250b4d534ad27d9f4cac980b47a40d0d0d/src/full/Agda/TypeChecking/Monad/Base.hs#L1555)
```haskell
data HighlightingLevel
  = None            -- ?
  | NonInteractive  -- ?
  | Interactive     -- ?
```

#### HighlightingMethod: [source](https://github.com/agda/agda/blob/e392d2250b4d534ad27d9f4cac980b47a40d0d0d/src/full/Agda/TypeChecking/Monad/Base.hs#L1566)
```haskell
data HighlightingMethod
  = Direct    -- via stdout
  | Indirect  -- via file system
```

#### Interaction: [source](https://github.com/agda/agda/blob/0716021c904186ca806a34fe110ae0fca4a3dd70/src/full/Agda/Interaction/InteractionTop.hs#L287)

```haskell
data Interaction
  = Cmd_load            FilePath [FilePath]
  | Cmd_constraints
  | Cmd_infer_toplevel  Rewrite Expression
  | Cmd_give            GoalIndex Range Expression
  ...

 type GoalIndex = Int
 type Expression = String
```

#### Rewrite: [source](https://github.com/agda/agda/blob/0716021c904186ca806a34fe110ae0fca4a3dd70/src/full/Agda/Interaction/BasicOps.hs#L212)
```haskell
data Rewrite = AsIs         -- ?
             | Instantiated -- no normalization
             | HeadNormal   -- ?
             | Simplified   -- something in between
             | Normalised   -- full normalization
```

#### Range: [source](https://github.com/agda/agda/blob/master/src/full/Agda/Syntax/Position.hs#L157)
```haskell
data Range = Range [Interval] | noRange
data Interval = Interval Position Position
data Position = Pn
  { srcFile :: some shit
  , posPos  :: Int -- character index, counting from 1.
  , posLine :: Int -- line number, counting from 1.
  , posCol  :: Int -- column number, counting from 1.
  }
```

examples of most usage:
```
(Range [Interval (Pn (Just (mkAbsolute "/some/path/to/file.agda")) 50 7 7) (Pn (Just (mkAbsolute "/some/path/to/file.agda")) 52 7 9)])
```

```
noRange
```

### List of examples (of almost all commands)

#### load
```haskell
IOTCM "/some/path/to/file.agda" NonInteractive Indirect (Cmd_load "/some/path/to/file.agda" [".", "/some/path/to/lib.agda"])
```

### compile
```haskell
IOTCM "/some/path/to/file.agda" NonInteractive Indirect (Cmd_compile MAlonzo "/some/path/to/file.agda" [".", "/some/path/to/lib.agda"])
```
  | Cmd_show_module_contents_toplevel
                        B.Rewrite
                        String
  | Cmd_search_about_toplevel B.Rewrite String
  | Cmd_solveAll
  | Cmd_infer_toplevel  B.Rewrite  -- Normalise the type?
                        String


### show constraints
```haskell
IOTCM "/some/path/to/file.agda" NonInteractive Indirect Cmd_constraints
```

### show metas
```haskell
IOTCM "/some/path/to/file.agda" NonInteractive Indirect Cmd_metas
```

### show module contents (global)
```haskell
IOTCM "/some/path/to/file.agda" None Indirect (Cmd_show_module_contents_toplevel Simplified "some expression")
```

### show module contents (goal-specific)
```haskell
IOTCM "/some/path/to/file.agda" NonInteractive Indirect (Cmd_show_module_contents Simplified 0 (Range [Interval (Pn (Just (mkAbsolute "/some/path/to/file.agda")) 50 7 7) (Pn (Just (mkAbsolute "/some/path/to/file.agda")) 52 7 9)]) "some expression")
```

### solve all constraints
```haskell
IOTCM "/some/path/to/file.agda" NonInteractive Indirect (Cmd_solveAll)
```

### infer  (global)
```haskell
IOTCM "/some/path/to/file.agda" None Indirect (Cmd_infer_toplevel Simplified "some expression")
```

### infer (goal-specific)
```haskell
IOTCM "/some/path/to/file.agda" NonInteractive Indirect (Cmd_infer Simplified 0 (Range [Interval (Pn (Just (mkAbsolute "/some/path/to/file.agda")) 50 7 7) (Pn (Just (mkAbsolute "/some/path/to/file.agda")) 52 7 9)]) "some expression")
```

### compute normal form (global)
```haskell
IOTCM "/some/path/to/file.agda" None Indirect (Cmd_compute_toplevel False "some expression")
```

### compute normal form (goal-specific)
```haskell
IOTCM "/some/path/to/file.agda" NonInteractive Indirect (Cmd_compute False 0 (Range [Interval (Pn (Just (mkAbsolute "/some/path/to/file.agda")) 50 7 7) (Pn (Just (mkAbsolute "/some/path/to/file.agda")) 52 7 9)]) "some expression")
```


### load highlighting info
```haskell
IOTCM "/some/path/to/file.agda" NonInteractive Indirect (Cmd_load_highlighting_info "/some/path/to/file.agda")
```

### highlight
```haskell
IOTCM "/some/path/to/file.agda" NonInteractive Indirect (Cmd_highlight 0 (Range [Interval (Pn (Just (mkAbsolute "/some/path/to/file.agda")) 50 7 7) (Pn (Just (mkAbsolute "/some/path/to/file.agda")) 52 7 9)]) "some expression")
```

### show implicit arguments
```haskell
IOTCM "/some/path/to/file.agda" NonInteractive Indirect (ShowImplicitArgs True)
```

### toggle implicit arguments
```haskell
IOTCM "/some/path/to/file.agda" NonInteractive Indirect ToggleImplicitArgs
```

### give
```haskell
IOTCM "/some/path/to/file.agda" NonInteractive Indirect (Cmd_give 0 (Range [Interval (Pn (Just (mkAbsolute "/some/path/to/file.agda")) 50 7 7) (Pn (Just (mkAbsolute "/some/path/to/file.agda")) 52 7 9)]) "some expression")
```

### refine
```haskell
IOTCM "/some/path/to/file.agda" NonInteractive Indirect (Cmd_refine 0 (Range [Interval (Pn (Just (mkAbsolute "/some/path/to/file.agda")) 50 7 7) (Pn (Just (mkAbsolute "/some/path/to/file.agda")) 52 7 9)]) "some expression")
```

### intro
```haskell
IOTCM "/some/path/to/file.agda" NonInteractive Indirect (Cmd_intro False 0 (Range [Interval (Pn (Just (mkAbsolute "/some/path/to/file.agda")) 50 7 7) (Pn (Just (mkAbsolute "/some/path/to/file.agda")) 52 7 9)]) "some expression")
```

### refine or intro
```haskell
IOTCM "/some/path/to/file.agda" NonInteractive Indirect (Cmd_refine_or_intro False 0 (Range [Interval (Pn (Just (mkAbsolute "/some/path/to/file.agda")) 50 7 7) (Pn (Just (mkAbsolute "/some/path/to/file.agda")) 52 7 9)]) "some expression")
```

### auto
```haskell
IOTCM "/some/path/to/file.agda" NonInteractive Indirect (Cmd_auto 0 (Range [Interval (Pn (Just (mkAbsolute "/some/path/to/file.agda")) 50 7 7) (Pn (Just (mkAbsolute "/some/path/to/file.agda")) 52 7 9)]) "some expression")
```

### context
```haskell
IOTCM "/some/path/to/file.agda" NonInteractive Indirect (Cmd_context Simplified 0 (Range [Interval (Pn (Just (mkAbsolute "/some/path/to/file.agda")) 50 7 7) (Pn (Just (mkAbsolute "/some/path/to/file.agda")) 52 7 9)]) "some expression")
```

### helper function (huh ?)
```haskell
IOTCM "/some/path/to/file.agda" NonInteractive Indirect (Cmd_helper_function Simplified 0 (Range [Interval (Pn (Just (mkAbsolute "/some/path/to/file.agda")) 50 7 7) (Pn (Just (mkAbsolute "/some/path/to/file.agda")) 52 7 9)]) "some expression")
```

### goal type
```haskell
IOTCM "/some/path/to/file.agda" NonInteractive Indirect (Cmd_goal_type Simplified 0 (Range [Interval (Pn (Just (mkAbsolute "/some/path/to/file.agda")) 50 7 7) (Pn (Just (mkAbsolute "/some/path/to/file.agda")) 52 7 9)]) "some expression")
```

### goal type & context
```haskell
IOTCM "/some/path/to/file.agda" NonInteractive Indirect (Cmd_goal_type_context Simplified 0 (Range [Interval (Pn (Just (mkAbsolute "/some/path/to/file.agda")) 50 7 7) (Pn (Just (mkAbsolute "/some/path/to/file.agda")) 52 7 9)]) "some expression")
```

### goal type & context infer
```haskell
IOTCM "/some/path/to/file.agda" NonInteractive Indirect (Cmd_goal_type_context_infer Simplified 0 (Range [Interval (Pn (Just (mkAbsolute "/some/path/to/file.agda")) 50 7 7) (Pn (Just (mkAbsolute "/some/path/to/file.agda")) 52 7 9)]) "some expression")
```

### case
```haskell
IOTCM "/some/path/to/file.agda" NonInteractive Indirect (Cmd_make_case 0 (Range [Interval (Pn (Just (mkAbsolute "/some/path/to/file.agda")) 50 7 7) (Pn (Just (mkAbsolute "/some/path/to/file.agda")) 52 7 9)]) "some expression")
```

### why in scope (global)
```haskell
IOTCM "/some/path/to/file.agda" None Indirect (Cmd_why_in_scope_toplevel "some expression")
```


### why in scope (goal-specific)
```haskell
IOTCM "/some/path/to/file.agda" NonInteractive Indirect (Cmd_why_in_scope 0 (Range [Interval (Pn (Just (mkAbsolute "/some/path/to/file.agda")) 50 7 7) (Pn (Just (mkAbsolute "/some/path/to/file.agda")) 52 7 9)]) "some expression")
```

### show version
```haskell
IOTCM "/some/path/to/file.agda" NonInteractive Indirect Cmd_show_version
```

## From `agda`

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
