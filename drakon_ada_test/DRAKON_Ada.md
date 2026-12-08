# DRAKON Ada

DRAKON Ada is a visual programming language that combines the user-friendliness and understandability of DRAKON diagrams with the power and correcteness of Ada.

## User manual

### Introduction

DRAKON Ada is an effort to provide a visual syntax for the Ada language, based on the DRAKON visual language.

The goal is to be able to express all of Ada's constructs using visual elements, in a clear and understandable manner.
The idea being to provide an easier entry point for people learning the language and to enable people who favor a visual programming style to code in Ada.

A guiding principle of the design is to keep it simple:

+ Reuse Ada's own keywords and introduce as few new keywords as possible
+ Provide one, and only one, way of expressing each thing

For more information about DRAKON, please see: https://drakon-editor.sourceforge.net/DRAKON.pdf

### Files

DRAKON Ada works with .drn files, which are sqlite3 databases created by DRAKON Editor, a Tcl/Tk 8.6 software.

From these .drn files, .ads/.adb files are generated using a custom Ada code generator built atop DRAKON Editor.

Each .drn file corresponds to a library unit, i.e., a package or task or standalone subprogram. These files can be named following GNAT's convention.

Each .drn file has a description which can have the following optional sections:

+ `spec_header`, placed at the top    of the .ads file
+ `spec_footer`, placed at the bottom of the .ads file
+ `body_header`, placed at the top    of the .adb file
+ `body_footer`, placed at the bottom of the .adb file

### Diagrams

Diagrams inside a .drn file correspond to language elements: subprograms, types, etc.

Diagrams consist of the following:

+ A single start icon and a single end icon
+ A parameter box to the right of the start icon
+ Action icons
+ Shelf icons (special actions)
+ Insertion icons (nested declarations)
+ Block icons
+ If icons
+ Select icons
+ Loop icons
+ Lines connecting icons

Each diagram has a description that may have the same optional sections as above:

+ `spec_header`, placed before the code in the generated specification
+ `spec_footer`, placed after  the code in the generated specification
+ `body_header`, placed before the code in the generated body
+ `body_footer`, placed after  the code in the generated body

### Parameter box

The parameter box contains (all are optional and independent):

+ First line: keywords, either from Ada or DRAKON Ada-specific

+ Middle lines: function parameters, one per line (without semicolons)

+ Last line: return type of a function after the keyword `return`

The DRAKON Ada-specific keywords appearing in the parameter box are:

+ `name:<name>`, which allows setting the name of the generated subprogram regardless of diagram name

  + Since diagram names must be unique, this is required for overloading

+ `order:<val>`, which allows manual control over the order in which declarations appear in the generated output

  + Default sorting is alphabetical
  + All declarations have `order:0` implicitly
  + To have something appear before/after, use negative/positive values for `order`

+ `nested`, which allows nested insertion of diagrams (see below)

  + A diagram with `nested` has no code generated except as an insertion

### Declaration placement

The location of declarations is controlled by two mutually-exclusive keywords:

+ `body`: places a declaration in the package body
+ `private`: places a declaration in the private part of the package specification

By default declarations go into the visible part of the package specification.

For standalone subprograms use `body` to avoid creating the .ads file.

### Declaration order

At each `order` level, declarations are emitted in the following order:

+ First come partial views of private types and visible declarations of expression functions;
+ Then come types and sybtypes;
+ Then come general declarations;
+ Finally come subprograms.

### Diagram types

Diagram type is controlled by keywords.

+ No keywords => a subprogram, procedure or function based on presence of 'return' line in parameter box
+ 'type' => a type
+ 'subtype' => a subtype
+ 'declare' => a general declaration

### Shelves

In DRAKON Ada, shelf icons are used to represent special actions, given by the word in the top box.

All shelves except 'for' and '<<>>' merge when present in succession.

Available shelves are (alphabetically):

#### ()

Used to define an aggregate, values in bottom box, one per line. Values are joined with ','.

Can be used to define enumerations too.

#### []

Used to define a container aggregate, values in bottom box, one per line. Values are joined with ','.

#### <<>>

Used to define a label, label name in bottom box.

#### declare

Used to provide declarations in a `declare` block before `begin`, declarations in bottom box.

Must appear at the top of the block, right after the block start icon. May be intercalated with 'declare' insertions.

Also used to provide declarations in the declarative region of a subprogram (between `is` and `begin`), declarations in bottom box.

Must appear near the top of a subprogram diagram (possibly below a 'with' prologue). May be intercalated with 'declare' insertions.

#### for

Emits a representation clause, text after 'for' and up to 'use' in bottom box.

Used to have proper indentation of representation clauses present in the same diagram defining a type (for locality).

#### when

Used to define a loop filter (Ada 2022), condition in bottom box. When merged takes 'and then' of all conditions.

#### with

Used to provide aspect specifications, single clause (preferrably) in bottom box. When merged, all clauses appear separated by commas after `with`.

Must appear together with a 'visible' prologue when used in private types and expression functions (as it pertains to the visible declaration).

#### visible

Used to provide the visible partial view of a private type. If not present, a private type will have no partial view.

+ If the text begins with 'type' then it is emitted verbatim
+ If not, then 'type', the type name and the (optional) discriminant are emitted before the text, so the text must begin with 'is'

Also used to provide a visible declaration of an expression function declared in the private part or body.

+ Being non-empty (e.g., a comment) is enough to emit the full declaration (name, parameters, return type).

Also used to provide a visible declaration for a 'declare' diagram in the private part, e.g., for deferred constants.

### Blocks

For DRAKON Ada, we extended DRAKON with a non-standard two-part icon representing a block.

This provides a clearer visual representation of Ada `begin`/`end` and other blocks.

The declarative part of a block is provided with a `declare` shelf as the first icon inside the block.

Based on the block start icon text, there are three possible cases:

+ Empty or a given name, sets the name of the block
+ Begins with `return` and a variable declaration, represents an extended return statement
+ String `record`, represents a record

### Selections

In DRAKON Ada, the selection visual word is used not only to represent `case` statements, but also:

+ The variant part of a record at the end of a `record` block
+ The `exception` handler at the end of a regular block

### Insertions

In order to avoid clutter when defining nested subprograms (or nested declarations in general), it is possible to insert the code generated by another diagram at a specific location using the insertion icon.
Inside the icon there must be the word `nested` followed by one of:

+ `declare`: means this is part of a `declare` region (i.e., combines with `declare` shelves)
  + When `body` is also provided inserts the `body` part of the diagram, otherwise the `spec` part
+ `body`: means this is inside a `begin` block, that is, a non-declarative part that implements a body.

and then the name of the diagram to be nested.

## Limitations

+ ~~Diagrams with `nested` cannot have insertion icons~~

## FAQ

Currently empty.
