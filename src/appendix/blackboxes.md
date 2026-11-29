# Blackboxes

**See also the official Clash documentation:** - [https://docs.clash-lang.org/compiler-user-guide/developing-hardware/primitives.html](https://docs.clash-lang.org/compiler-user-guide/developing-hardware/primitives.html)

Clash takes Haskell functions and translates them into Verilog/VHDL circuits. Clash does this translation by breaking up the functions into smaller functions recursively, and translating each sub-function. Most of the time, this automatic translation is exactly what you want.

But sometimes you'd like to control how Clash translates a part of your code. You can do this through a blackbox. A blackbox simply defines a translation from a Haskell function into the corresponding HDL. You can then provide this blackbox to the Clash compiler, which tells the compiler "for translating this Haskell function in my code, I'd like you to use my custom HDL template rather than you (the compiler) deriving a HDL implementation by translating the basic primitives".

Blackboxes have a few advantages:
- They allow you to use pre-existing hardware cores written in another language, provided you write the corresponding Haskell simulation function
- They allow you to define a HDL translation for non-synthesizable Haskell code
- They allow you to define custom vendor-specific primitives and work natively with them in Clash

In fact, most of Clash's built-in translation already uses blackboxes! The compiler simply passes in a set of known blackboxes as part of the compilation step without informing the user.

## Designating a function as a blackbox

A regular Haskell function needs two things:

- A function name and type definition
- A function body (also known as the implementation)

To annotate a function as a blackbox, we need to do two additional things:
- Annotate the Haskell function with an `OPAQUE` pragma, so Haskell will not optimize away the function name
- Provide a template to Clash that maps the function name and inputs into an output HDL

If you already know the desired HDL output, you might first write the HDL template and then write the Haskell function to match the template behavior. Conversely, if you already have the Haskell function, then you will write the HDL template to output HDL that matches the Haskell behavior.

The Haskell function body is used during Haskell simulation while the translation logic is used during HDL translation. Notably, Clash does not check the simulation logic correctly emulates the translated HDL logic. It is therefore possible to write an HDL translation that has different logic than the Haskell function body. This incorrect translation will result in bugs where Haskell simulation will behave one way and the translated HDL another way. We will discuss how to prevent this issue in a later section, which includes solutions such as cosimulation.

**An example**

Let's take a look at an example provided by the Clash compiler source code.

From `Clash/Sized/Internal/Signed.hs`:
```
(*#) :: KnownNat n => Signed n -> Signed n -> Signed n
(S a) *# (S b) = fromInteger_INLINE (a * b)
{-# OPAQUE (*#) #-}
```

You can see that `(*#)` is just a regular Haskell function with an `OPAQUE` pragma, albeit with a slighly complex function definition (which is not important for our topic). This definition fulfills the first three of our four requirements for a blackbox function.

To fulfill the last requirement of a translation, we must look at the files `clash-lib/prims/${BACKEND}/Clash_Sized_Internal_Signed.primitives.yaml`. Since the translation is different between different HDL output languages, Clash defines one for the Verilog family of languages and another one for VHDL.

<!-- tabs: (System)Verilog | VHDL -->
<div>

In `clash-lib/prims/commonverilog/Clash_Sized_Internal_Signed.primitives.yaml`
```
BlackBox:
  name: Clash.Sized.Internal.Signed.*#
  kind: Expression
  type: '(*#) :: KnownNat n => Signed n -> Signed n -> Signed n'
  template: ~ARG[1] * ~ARG[2]
```

</div>
<div>

In `clash-lib/prims/vhdl/Clash_Sized_Internal_Signed.primitives.yaml`
```
BlackBox:
  name: Clash.Sized.Internal.Signed.*#
  kind: Expression
  type: '(*#) :: KnownNat n => Signed n -> Signed n -> Signed n'
  template: resize(~ARG[1] * ~ARG[2], ~LIT[0])
```

</div>


The `name` and `type` field reflect the corresponding Haskell function's name and type, which allows the Clash compiler to associate the desired blackbox translation with the specific function. The file can be named anything, as long as it ends with `.primitive.yaml`. Clash injests all `*.primitive.yaml` files during compilation and uses the `name:` field to associate the blackbox translation with the Haskell function.

The `kind` field can be one of two options: expressions and declarations. The difference is actually quite simple: expressions are put inline in the output HDL, while declarations are given newlines and assigned a `RESULT` wire to make the output HDL easier to read. It's entirely a stylistic convenience. You'll see an example of a declaration later.

The `template` function defines the HDL output for the given function. So, specifically, the Clash code

```
x, y :: Signed 8
x *# y
```

would translate to 

`x * y`

for (System)Verilog and

`resize(x * y, 8)`

for VHDL in the output.

There are two main ways of defining the translation for a blackbox:
- Static templates, which are basically copy-and-paste templates with some simple template macros. The `(*#)` example above uses a static template approach.
- Template functions, which are Haskell functions that offer full expressivity on defining translation logic, at the cost of increased complexity

We discuss each in turn below.

## Defining a translation with static templates

We have already seen the example above

```
BlackBox:
  name: Clash.Sized.Internal.Signed.*#
  kind: Expression
  type: '(*#) :: KnownNat n => Signed n -> Signed n -> Signed n'
  template: resize(~ARG[1] * ~ARG[2], ~LIT[0])
```

You'll notice all templates contain one or more symbols that look like `~SYMBOL` or `~SYMBOL[]`. These are called **holes** and they define logic that the Clash compiler is supposed to fill in at compile time.

These holes are defined by Clash's custom templating language. This language is not well documented. A helpful (but incomplete) list of holes is provided by the [official Clash documentation](https://docs.clash-lang.org/compiler-user-guide/developing-hardware/primitives.html) and a complete list of supported holes is defined [in the source code]() as part of the template language parser.

Simple (and therefore most) templates will only use a couple holes, typically `~ARG[n]`. However, Clash supports a number of more complex holes, including conditional logic, that allows one to change the template definition based on Clash variables such as whether the active edge is rising or falling, or whether an input parameter is a scalar. These variables are evaluated at compile-time and produce a static template.

Here's an example of a more complex template, from `Clash/Explicit/BlockRam.hs`, which contains a number of logic holes (all taking the shape `~SYMBOL` or `~SYMBOL[]`)
```
BlackBox:
  name: Clash.Explicit.BlockRam.blockRam#
  kind: Declaration
  type: |-
    blockRam#
      :: ( KnownDomain dom        ARG[0]
         , HasCallStack  --       ARG[1]
         , NFDataX a )   --       ARG[2]
      => Clock dom       -- clk,  ARG[3]
      -> Enable dom      -- en,   ARG[4]
      -> Vec n a         -- init, ARG[5]
      -> Signal dom Int  -- rd,   ARG[6]
      -> Signal dom Bool -- wren, ARG[7]
      -> Signal dom Int  -- wr,   ARG[8]
      -> Signal dom a    -- din,  ARG[9]
      -> Signal dom a
  template: |-
    -- blockRam begin
    ~GENSYM[~RESULT_blockRam][1] : block
      signal ~GENSYM[~RESULT_RAM][2] : ~TYP[5] := ~CONST[5];
      signal ~GENSYM[rd][4]  : integer range 0 to ~LENGTH[~TYP[5]] - 1;
      signal ~GENSYM[wr][5]  : integer range 0 to ~LENGTH[~TYP[5]] - 1;
    begin
      ~SYM[4] <= to_integer(~ARG[6])
      -- pragma translate_off
                    mod ~LENGTH[~TYP[5]]
      -- pragma translate_on
                    ;
      ~SYM[5] <= to_integer(~ARG[8])
      -- pragma translate_off
                    mod ~LENGTH[~TYP[5]]
      -- pragma translate_on
                    ;
    ~IF ~VIVADO ~THEN
      ~SYM[6] : process(~ARG[3])
      begin
        if ~IF~ACTIVEEDGE[Rising][0]~THENrising_edge~ELSEfalling_edge~FI(~ARG[3]) then
          if ~ARG[7] ~IF ~ISACTIVEENABLE[4] ~THEN and ~ARG[4] ~ELSE ~FI then
            ~SYM[2](~SYM[5]) <= ~TOBV[~ARG[9]][~TYP[9]];
          end if;
          ~RESULT <= fromSLV(~SYM[2](~SYM[4]))
          -- pragma translate_off
          after 1 ps
          -- pragma translate_on
          ;
        end if;
      end process; ~ELSE
      ~SYM[6] : process(~ARG[3])
      begin
        if ~IF~ACTIVEEDGE[Rising][0]~THENrising_edge~ELSEfalling_edge~FI(~ARG[3]) then
          if ~ARG[7] ~IF ~ISACTIVEENABLE[4] ~THEN and ~ARG[4] ~ELSE ~FI then
            ~SYM[2](~SYM[5]) <= ~ARG[9];
          end if;
          ~RESULT <= ~SYM[2](~SYM[4])
          -- pragma translate_off
          after 1 ps
          -- pragma translate_on
          ;
        end if;
      end process; ~FI
    end block;
    --end blockRam

```

As you can see, non-trivial logic can quickly make these templates difficult to read. Luckily, one rarely needs to write complex blackbox definitions in practice. When one does, a few options exist:
- Where possible, decompose a complex blackbox into a set of simpler blackboxes
- Use cosimulation to avoid having to create a blackbox entirely
- Write a templateFunction (see below) instead of a static template 

## Defining a blackbox translation with template functions

We can also use a template function to define a blackbox translation for Clash. These functions are similar to static templates in that they can contain compile-time logic and output a static template. However, unlike static templates' builtin logic operators, template functions are Haskell functions and therefore support a larger set of logic.

We can look at an example of a template function from the Clash compiler.

In `commonverilog/Clash_Sized_Internal_BitVector.primitives.yaml`

```
- BlackBoxHaskell:
    name: Clash.Sized.Internal.BitVector.index#
    type: 'index# :: KnownNat n => BitVector n -> Int -> Bit'
    templateFunction: Clash.Primitives.Sized.BitVector.indexBitVectorCV
```

The `yaml` file looks similar to the `(*#)` static template earlier, except it provides a `templateFunction` rather than a `template`. This `templateFunction` refers back to a Haskell function that can be called to generate a template.

The template function must have type `BlackBoxFunction`, which is a type alias for the real signature type. The function takes in the same inputs as the static template and outputs either an error `String` or a tuple `(BlackBoxMeta, BlackBox)` which contains the output template.

In `Clash.Netlist.BlackBox.Types`:
```
type BlackBoxFunction
   = Bool               -- caller needs a declaration?
  -> S.Text             -- name of the primitive
  -> [Either Term Type] -- the call's arguments
  -> [Type]             -- result types
  -> NetlistMonad (Either String (BlackBoxMeta, BlackBox))
```

Now we can look at the corresponding blackbox function for `index#`.

In `Clash/Primitives/Sized/BitVector.hs`:
```
indexBitVectorCV :: BlackBoxFunction
indexBitVectorCV _isD _primName args _ty =
  pure $ case runParse template of
    Success t -> Right (emptyBlackBoxMeta{bbKind = TExpr}, BBTemplate t)
    _ -> Left "indexBitVectorCV: could not parse index template"
 where
  -- Select the template before validation: a ~LIT inside a ~IF would also
  -- require a literal argument when that branch is not selected.
  template
    | [_nTy, _kn, _bv, Left ix] <- args
    , isLiteral ix
    = "~VAR[bv][1][~LIT[2]]"
    | otherwise
    = "~VAR[bv][1][~ARG[2]]"
```
As explained by the type alias, `indexBitVectorCV` takes in four arguments. Only the `args` input is used by the template function. The function simply runs `runParse template` and outputs a blackbox on a success (and error string on failure). `template` itself is just a Haskell guard statement, that says if `ix` is literal (`isLiteral`) value argument (`Left ix`), then output `"~VAR[bv][1][~LIT[2]]"`. Otherwise, output `"~VAR[bv][1][~ARG[2]]"`.

For more details, we defer to the [Clash blackbox documentation](https://hackage-content.haskell.org/package/clash-lib-1.10.4/docs/Clash-Netlist-BlackBox.html). Notably, the blackbox functions are part of `clash-lib` and not `clash-prelude`, which is a divergence from most of the other functions we mention in this book. Simply put, the blackbox functions are much more dependent on Clash's internal representations than most other functions, so they are part of the Clash compiler library and are more likely to break with an internal Clash compiler change.


## The hasBlackBox annotation
Clash also provides a separate annotation, hasBlackBox, which throws an error at compile-time if Clash cannot find a blackbox template for the annotated function. This annotation is useful because if you forget to include a blackbox template, Clash will give a nice error with the corresponding function name rather than a more generic Clash error message.

```
(*#) :: KnownNat n => Signed n -> Signed n -> Signed n
(S a) *# (S b) = fromInteger_INLINE (a * b)
{-# OPAQUE (*#) #-}
{-# ANN (*#) hasBlackBox #-}
```

## Defining blackbox templates inline

You can also define the template inline within your Clash code if you don't wish to have separate `*.primitive.yaml` files.

Example:
```
{-# ANN (*#) (
  InlineYamlPrimitive [Verilog, SystemVerilog] [__i|
       BlackBox:
         name: '(*#)
         kind: Expression
         template: ~ARG[1] * ~ARG[2]
     |]) #-}
```

## Linking the template files during Clash compilation
During compilation, the Clash compiler needs to know where to look for the blackbox template files. There are a few ways of doing this:
- Providing a `-i <dirName>` flag via the CLI will include all `*.primitive.yaml` files inside `<dirName>`. `-i` will only accept directories (not individual files) and multiples directories can be passed with a colon, ie `-i <dirName1>:<dirName2>`.
- Add the files to `clash-compiler/clash-lib/prims/<backend>`, where `<backend>` is one of `common`, `commonverilog`, `verilog`, `systemverilog`, or `vhdl`. Clash always checks these locations during compilation.
- Use a `{-# ANN module (Primitive [<backend>] ("<dirName>")) #-}` annotation, which tells the compiler to load `<dirName>` and look for primitive files there.
- Add the template inline with an inline annotation (see above).

When defining a template, you can specify a language or "common". If Clash finds a translation for both common and the specific language, it will prefer the specific language. If multiple templates with the same name and level of specificity are passed, Clash will overwrite earlier templates with later ones.

## Further reading
Clash blackboxes is one of the deeper subjects in the Clash ecosystem. There are other features and ways of constructing blackboxes that are not covered in this section. For example, [`inst` is a new and recommended way of creating blackboxes](https://clash-lang.discourse.group/t/using-blackbox-to-instantiate-some-hdl/52/2). We leave further exploration up to the reader and may revise this section at a later date.
