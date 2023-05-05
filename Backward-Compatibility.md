Backward Compatibility.

## SPVM Language

There is currently no stated policy to keep the backward compatibility of the SPVM language.

If you look at Changes, you will notice that a lot of backward compatibility are broken .

However, this is inconvenient. Therefore, we list the grammars and features that will probably be kept backward compatible.

### The names of keywords:

The following names of the keywords are probably kept backward compatible (This is writen before 2023-04-25).

These are all keywords in SPVM 0.972.

The has_impl keyword was renamed to the can keyword (0.971005 2023-04-25).

The ref keyword was renamed to the type_name keyword (0.972 2023-05-04).

```
# Keywords
alias
allow
as
break
byte
can (Added 0.971005 2023-04-25)
case
cmp
class
class_id
copy
compile_type_name (0.972 2023-05-04)
default
die
divui
divul
double
dump
elsif
else
enum
eq
error
error_code
eval
extends
for
float
false
gt
ge
has
has_impl (Removed 0.971005 2023-04-25)
if
isa
isweak
is_type
is_read_only
interface
int
interface_t
last
length
lt
le
long
make_read_only
my
mulnum_t
method
mutable
native
ne
next
new
new_string_len
of
our
object
print
private
protected
public
precompile
pointer
ref (Deprecated and will be removed 0.972 2023-05-04)
refcnt
remui
remul
return
require
required
rw
ro
say
set_error_code
static
switch
string
short
scalar
true
type_name (Added 0.972 2023-05-04)
undef
unless
unweaken
use
version (Added 0.9707 2023-04-19)
void
warn
while
weaken
wo
INIT
__END__
__CLASS__
__FILE__
__LINE__
```

If new keywords are added to Perl with a different meaning, we will not use them.

The reason for this is simply that our implementation was earlier, and we learned from the keywords used in the object-oriented CPAN modules and object-oriented keywords in Raku(Perl 6), and we already released <a href="https://metacpan.org/search?size=20&q=SPVM">more than 20 SPVM modules on CPAN</a>(This was written at 2023-04-06). If keywords are changed, it is a lot of work to keep up with the changes.

Below are answers to your concerns.

Class variables are defined by `our`, not `common field`.

Fields are defined by `has`, not `field`.

Field getters and setters are defined by `ro`, `wo`, or `rw`, not `redaer` or `writer`.

Class methods are defined by `static method`, not `common method`.

Inheritances are defined by `extends`, not `isa`.

Interfaces are defined by `interface_t` not `role`.

Having interfaces is declared by `interface`, not `does`.

Weak references are checked using `isweak` not `is_weak`.

## SPVM::Builder

### SPVM::Builder::Util::API

- create_make_rule_native (Maybe Stable)
- create_make_rule_precompile (Maybe Stable)

### SPVM::Builder::API

- new (Maybe Stable)

- build_dynamic_lib_dist_precompile (Maybe Stable)

- build_dynamic_lib_dist_native (Maybe Stable)

### SPVM::Builder::Config

- new (Maybe Stable)
- new - file option (Maybe Stable)
- new_c (Maybe Stable)
- new_c99 (Maybe Stable)
- new_c11 (Maybe Stable)
- new_gnu99 (Maybe Stable)
- new_gnu11 (Maybe Stable)
- new_cpp (Maybe Stable)
- new_cpp11 (Maybe Stable)
- new_cpp17 (Maybe Stable)
- use_resource (Maybe Stable)
- add_source_file (Maybe Stable)
- add_ccflag (Maybe Stable)
- add_static_lib (Maybe Stable)
- add_lib (Maybe Stable)
- add_ldflag (Maybe Stable)
- force (Maybe Stable)
- quiet (Maybe Stable)
- ext (Maybe Stable)

## Standard Modules

### Complex_2f

(Maybe Stable)

### Complex_2d

(Maybe Stable)

## CPAN Modules

## Math

- complexf (Maybe Stable)
- complex (Maybe Stable)
- caddf (Maybe Stable)
- csubf (Maybe Stable)
- cmulf (Maybe Stable)
- cscamulf (Maybe Stable)
- cdivf (Maybe Stable)
- cadd (Maybe Stable)
- csub (Maybe Stable)
- cmul (Maybe Stable)
- cscamul (Maybe Stable)
- cdiv (Maybe Stable)
- csinf (Maybe Stable)
- ccosf (Maybe Stable)
- ctanf (Maybe Stable)
- csin (Maybe Stable)
- ccos (Maybe Stable)
- ctan (Maybe Stable)

## Binary Compatibility

### How developers can keep binary compatibility of SPVM

SPVM is designed to keep binary compatibility.

Even if the SPVM language itself is upgraded, previously installed SPVM modules and applications will work correctly without experiencing segmentation faults.

However, whether or not SPVM developers will actually keep binary compatibility is pending until version 1.0.

Here is how developers can keep binary compatibility after version 1.0 is reached.

### Requirement 1: Do not change the SPVM operation code implementation defined in spvm_implement.h

Binary compatibility is not kept if the implementation of the SPVM operation code defined in spvm_implement.h is changed.

This is because the precompiled code contains the implementation of the operation code defined in spvm_implement.h.

On the other hand, implementation changes in spvm_api.c will not affect binary compatibility.

### Requirement 2: Do not change the Native API order defined in spvm_native.h

Binary compatibility is not be kept if the order of Native APIs defined in spvm_native.h is changed (i.e., the IDs are changed in the documentation).

### Requirement 3: Do not change the enumeration value published to users.

Do not change the <a href="https://metacpan.org/dist/SPVM/view/lib/SPVM/Document/Language.pm#Enumeration">enumeration value</a> published to users. 

A getting enumeration value is replaced to an L<interger literal|/"Integer Literal"> at compilation time.

For this, if an enumeration value is changed after first publication to users, the binary compatibility is not kept.

