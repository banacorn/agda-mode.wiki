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

##### Interaction: [source](https://github.com/agda/agda/blob/0716021c904186ca806a34fe110ae0fca4a3dd70/src/full/Agda/Interaction/InteractionTop.hs#L287)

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

##### Rewrite: [source](https://github.com/agda/agda/blob/0716021c904186ca806a34fe110ae0fca4a3dd70/src/full/Agda/Interaction/BasicOps.hs#L212)
```haskell
data Rewrite = AsIs         -- ?
             | Instantiated -- no normalization
             | HeadNormal   -- ?
             | Simplified   -- something in between
             | Normalised   -- full normalization
```

##### Range: [source](https://github.com/agda/agda/blob/master/src/full/Agda/Syntax/Position.hs#L157)
```haskell
data Range = Range [Interval]
data Interval = Interval Position Position
data Position = Pn
  { srcFile :: FilePath
  , posPos  :: Int -- character index, counting from 1.
  , posLine :: Int -- line number, counting from 1.
  , posCol  :: Int -- column number, counting from 1.
  }
```
