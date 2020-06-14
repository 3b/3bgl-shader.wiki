### CL API

```lisp
(generate-stage stage main &key backend version extensions expand-uniforms)
```

* `stage` is `:fragment`,`:vertex` etc (or `:vertex-shader` etc)

* `main` is symbol naming entry point function for that stage (which
will be output as `main` function in glsl code

* `backend` should allow specifying generation of `:glsl` or `:spirv`

* `version` specifies contents of `#version XYZ` in output, and
should control code generation, and error checking for use of features
that don't exist in that version

* `extensions` adds `#extension foo enable` in generated GLSL, and
should control checking for use of unspecified extensions

* `expand-uniforms` controls detail of info about uniforms returned


(`version`,`extensions` could also control translation of code, for
example generating an inline expansion to calculate an operation if
the target version doesn't have a particular function)

return values:

* generated GLSL code as a string

* uniforms as list of

    ```lisp
    (lisp-name "glslName" . PROPERTIES)
    ```

* attributes, same format as uniforms

* buffers: list of

    ```lisp
    (lisp-name "glslName" :layout <qualifier> :components <slots>)
    ;; <qualifier> is list of keywords for layout qualifiers
    ;; <slots> is list of something like
    (name type)
    ```

* structs: list of

    ```lisp
    (lisp-name "glslName" . <slots>)
    ;; <slots> is list of something like
    (name type)
    ```


When `expand-uniforms` is specified, the `PROPERTIES` for a particular
uniform contains `:components components`, where `components` is a
list of lists of slot names and array indices of individual components
of struct/array uniforms, like `(foo bar 1 baz)` for uniform
`foo.bar[1].baz`

#### defining shader code

the package `3bgl-shaders/cl` is intended to be `:use`d in shader
packages in place of `cl`, and contains (CL) macros for `defun` etc. that
expand to calls to `3bgl-shaders::compile-form` with body, so the definition forms do something useful when compiled as CL code, for example with `C-c C-c` in slime/sly. A file compiler would just interpret them directly.


When the `compile-form` form is loaded, it does initial compilation of
the form, registers it as a known function/type/whatever, etc.

If the lambda list changed, it also recompiles anything that calls it.

`Compile-form` also runs `*modified-function-hook*` for any
(re)defined function or function known to call a (re)defined
function. (used by user code to enable live recompilation of shaders
in use)


### misc features


`@` is a convenience macro for slot access, `(@ a b)` -> `(slot-value a 'b)`

`.XYZW`, `.RGBA`, `.STPQ` are allowed for vector swizzle

`(vector 1 2 3)` can be used for some initialization of glsl arrays, expands to `{1,2,3}`. Probably should be able to expand into something like `int[](1,2,3)` for use in other contexts.

```lisp
(let ((A (vector 1 2 3 4)))
    (declare (type (:int 4) a))
    a)
;; {
;;    int a[4] = {1, 2, 3, 4};
;;    a;
;;  };
```

Statement vs Expression contexts, in particular for `IF` forms.

```lisp
    (if (> a b) a b)
;;     if ((a > b)) {
;;       a;
;;     } else {
;;       b;
;;     };

;; vs
    (+ (if (> a b) a b) 2))
;;  (((a > b)?a:b) + 2);

```
### types

base types are just lower-case glsl type names as keywords

```lisp
:int, :float, :vec2, :vec3, :vec4, :mat4, :mat4x4, etc
```

in some places, arrays are indicated as `(type count)`.

aggregate types are defined by `defstruct` or `interface`

### names

everything is named by lisp symbols, by default automatically
translated to glsl style names. optionally, `name` can in some places
be `(lisp-name "glslName")` to control translation of symbol to glsl
name if required. (and in other places it can be specified that way
but doesn't work right)

### data structure/globals/etc

#### structures

```lisp
(defstruct name &rest slots)
```

slots:
```lisp
(name type &rest args)
```

arrays in slots are specified as `(name (type count) ...)`, with `:*`
possibly allowed for last slot to specify arbitrary size

```lisp
(defstruct anim-data
  (length :uint)
  (num-bones :uint)
  (keys (:uint 64)))

;; struct animData {
;;   uint length;
;;   uint numBones;
;;   uint keys[64];
;; };
```

#### constants

```lisp
(defconstant name value type)
```

constructors and some simple math is allowed in `value`

```lisp
(defconstant +light-position+ (vec3 4 4 -5) :vec3)
;; const vec3 LIGHT_POSITION = vec3(4, 4, -5);

(defconstant +env-map-scale+ (vec2 (/ 0.5 pi) (/ pi)) :vec2)
;; const vec2 ENV_MAP_SCALE = vec2((0.5 / pi), (1.0 / pi));


```

#### uniforms, in, out, attribute

```lisp
(uniform name type &key stage location internal layout qualifiers default)
(input name type &key stage location qualifiers)
(output name type  &key stage location qualifiers)
(attribute name type &key location) ;; possibly unused now/replaced by input?
```

ex:

```lisp
(input position :vec4 :location 0)
;; layout(location = 0) in vec4 position;
(input (uv "gl_MultiTexCoord0") :vec4)
;; in vec4 gl_MultiTexCoord0;

(input material-id :int :stage :fragment :qualifiers (:flat))
;; flat in int materialId;

(output color :vec4 :stage :fragment)
;; out vec4 color;


(uniform mv :mat4) ;; model-view matrix
;; uniform mat4 mv;

(uniform tex0 :sampler-2d :layout (:set 0 :binding 0))
;; layout(set = 0,binding = 0) uniform sampler2D tex0;

(uniform counter :atomic-uint :layout (:binding 0 :offset 0))
;; layout(binding = 0,offset = 0) uniform atomic_uint counter;


(uniform anim-instance-init :image-2d :location 0
                                      :layout (:r32i t)
                                      :qualifiers (:restrict))
;; layout(location = 0,r32i) restrict uniform image2D animInstanceInit;

```

`stage` specifies a particular definition only applies to specified
stage (mostly needed when multiple stages have same `in` or `out` with
different definitions, though with `varyings` that is less common)

`location` specifies `location` layout qualifier, to control which
vertex attribute is used, etc.

`qualifiers` is a list of qualifiers, like `(:no-perspective)`

`layout` is other layout qualifiers, as a plist of `:name` `value`

`default` specifies a default value for uniforms




#### shared

```lisp
(shared name type &key stage layout qualifiers)
```

```lisp
(shared temp (:float 8192))
;; shared float temp[8192];
```

#### `interface`

common defining form for aggregates for in, out, uniform blocks, SSBOs, etc

```lisp
(interface name (&key in out uniform buffer layout)
  &rest slots)
```


`in`,`out`,`uniform` are either `T`,`<name>` or `(&key vertex fragment
...)`.  `T` means make slots directly available in all stages,
`<name>` makes the aggregate visible in all stages as `<name>`, and
the list form makes it available in specified stages with specified
name.

For geometry shader, specify `in` like `:in (:geometry (ins "ins" :*))` to
get an array of inputs


`slots` are `(name type &rest qualifiers)`, where qualifiers are
keywords naming slot qualifiers. Final slot in SSBO can use `(type
:*)` to indicate array filling rest of buffer

`layout` is a plist layout qualifiers like `binding` or `std430`. If
value is `T`, it is output as just the name, otherwise as `name = value`

in/out:

```lisp
(interface varyings (:out (:vertex outs)
                     :in (:fragment ins))
  (position :vec4)
  (normal :vec3)
  (color :vec4 :flat)
  (uv :vec4)
  (eye-direction :vec3)
  (light-direction :vec3))


;;; in vs:
;; out varyings {
;;   vec4 position;
;;   vec3 normal;
;;   flat vec4 color;
;;   vec4 uv;
;;   vec3 eyeDirection;
;;   vec3 lightDirection;
;; } outs;

;;; in fs:
;;in varyings {
;;  vec4 position;
;;  vec3 normal;
;;  flat vec4 color;
;;  vec4 uv;
;;  vec3 eyeDirection;
;;  vec3 lightDirection;
;;} ins;

```

uniforms:

```lisp
(interface vs (:uniform (:vertex vs)
               :layout (:binding 1))
  (p :mat4 :row-major)
  (mv :mat4))

;; layout(binding = 1) uniform vs {
;;   rowmajor mat4 p;
;;   mat4 mv;
;; } vs;


```


SSBOs

```lisp

(defstruct lighting-node
  (foo :vec4)
  (children (:uint 4)))

(interface -light-volumes (:buffer (:fragment light-volumes)
                           :layout (:binding 0 :std430 t))
  (nodes (lighting-node :*)))

;; struct lightingNode {
;;   vec4 foo;
;;   uint children[4];
;; };
;;
;; layout(binding = 0,std430) buffer LightVolumes {
;;   lightingNode nodes[];
;; } lightVolumes;

```


### function definition/code

```lisp
(defun name (&rest args)
  (declare (declarations))
  ...)
```

args:

`&key` and `&optional` are partially supported?

```lisp
(defun foo (a &key b c)
  (return (+ (.x a) (.y b) (.z c))))

(defun bar (a &optional (b 1))
  (return (+ (.x a) b)))

(defun solid ()
  (setf color
        (vec4 (foo (@ ins color) :c (vec3 3 4 5) :b (vec3 1 2 3)) 
              (bar (@ ins color) 1)
              0 1)))

```

->

```glsl

void foo (vec4 a, vec3 b, vec3 c) {
  ((a.x + b.y) + c.z);
}
float bar (vec4 a, int b = 1) {
  return (a.x + b);
}
void main () {
  color = vec4(foo(ins.color, vec3(1, 2, 3), vec3(3, 4, 5)),
               bar(ins.color, 1),
               0, 1);
}

```

declarations:

* `(values)` to specify `void` return

* `(values type)` to specify return type

* type declarations work like CL, `(type foo var1 var2)` to specify `VAR1` and `VAR2` are of type `FOO`, or `(foo var1 var2)` as shortcut for same

    argument,variable, and return types are usually inferred, but can specify them if needed.


* `(out x)` `(inout y)` to specify function arguments are `out` or `inout`

* `ignore`, `ignorable` as in CL

* `(layout (:in nil :local-size-x 64))` for compute shaders

* `(layout (:in :points) (:out :line-strip :max-vertices 6))` for geometry shaders

* `(laout (:in nil :early-fragment-tests :early-fragment-tests))` for frag shaders

    -> `layout(early_fragment_tests) in;` (not sure why this one doesn't allow `T` instead of repeating the name)

### macros

`defmacro` and `macrolet` as CL, body is compiled as CL code,
generates DSL code based on DSL code passed as input

Compiler macros and symbol macros possibly work as in CL as well?


### partial list of CL forms/operators etc that do or should work the same as or similarly to CL (glsl semantics where they don't match CL, and some extended to vector types)

```lisp
DEFUN
DEFSTRUCT ;; not quite same syntax
DEFCONSTANT ;; with extra type argument
DEFMACRO
LET LET* ;; expand to `{}` block(s) with variable renaming if needed, so similar scoping rules to CL
;; need to `DECLARE` types for local variables with aggregate types
FLET LABELS ;; todo
MACROLET SYMBOL-MACROLET
DEFINE-COMPILER-MACRO DEFINE-SYMBOL-MACRO  ;; not sure if these work or not
IF WHEN UNLESS
SETF
INCF DECF ;; work on GLSL vector types too
> >= <= <
= /= ;; more like EQUAL/EQUALP, work on aggregates
AND OR ;; variable arity
NOT
+ - * / ;; variable arity, work on vector,matrix types as glsl
1+ 1-
FLOOR TRUNCATE ROUND CEILING ABS MOD ;; might not match CL semantics, mod expands to `%` for integral args
MIN MAX
LOGAND LOGIOR LOGNOT LOGXOR
ZEROP
AREF ;; (works on glsl vec/matrix types in addition to actual arrays)
DOTIMES ;; expands to simple for loop
PROGN
FLOAT ;; is glsl constructor so doesn't accept 2nd argument to specify float type
CASE ;; expands to `IF` tree, so usable in expressions, but must supply `t` clause in that case
COND
SIN COS TAN ASIN ACOS ATAN SINH COSH TANH ASINH ACOSH ATANH
EXP LOG EXPT SQRT
ASH ;; limited to constant shifts?
```

differences:
`LENGTH ` is glsl `length()`, not `CL:LENGTH`

`EQUAL` is glsl component-wide `equal()`, not `CL:LENGTH `

no implicit return, `RETURN` is glsl `return` not `CL:RETURN` (returns from function, instead of `NIL` block)

no multiple values

no complex or bignums, glsl type conversion rules

### glsl things

`(discard)` -> `discard;`,

