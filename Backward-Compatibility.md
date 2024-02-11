Backward Compatibility.

## Policy of Keeping Backward Compatibility

There is currently no policy to keep the backward compatibility of the SPVM language.

If you look at <a href="https://github.com/yuki-kimoto/SPVM/blob/master/Changes">Changes</a>, you see a lot of breaking backward compatibility.

You expect backward compatibility to improve little by little as more modules are released to CPAN. For now, there are <a href="https://metacpan.org/search?size=20&q=SPVM">more than 100 SPVM modules on CPAN</a>.

## Keywords

The following names of the keywords are probably kept backward compatible(a few will be changed).

These are all keywords in SPVM 0.989070.

```
# Keywords
alias
allow
args_width
as
basic_type_id
break
byte
can
case
cmp
class
compile_type_name
copy
default
die
div_uint
div_ulong
double
dump
elsif
else
enum
eq
eval
eval_error_id
extends
for
float
false
gt
ge
has
if
interface
int
interface_t
isa
isa_error
isweak
is_compile_type
is_type
is_error
is_read_only
last
length
lt
le
long
make_read_only
method
mod_uint
mod_ulong
mulnum_t
mutable
my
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
return
require
required
rw
ro
say
static
switch
string
short
scalar
true
type_name
undef
unless
unweaken
use
version
void
warn
while
weaken
wo
INIT
__END__
__PACKAGE__
__FILE__
__LINE__
```

If new keywords are added to Perl with a different meaning, we will not use them.

The reason for this is simply that our implementation was earlier, and we learned from the keywords used in the object-oriented CPAN modules and object-oriented keywords in Raku(Perl 6), and we already released <a href="https://metacpan.org/search?size=20&q=SPVM">more than 100 SPVM classes on CPAN</a>. If keywords are changed, it is a lot of work to keep up with the changes.

Below are answers to your concerns.

Class variables are defined by `our`, not `common field`.

Fields are defined by `has`, not `field`.

Field getters and setters are defined by `ro`, `wo`, or `rw`, not `redaer` or `writer`.

Class methods are defined by `static method`, not `common method`.

Inheritances are defined by `extends`, not `isa`.

Interfaces are defined by `interface_t` not `role`.

Having interfaces is declared by `interface`, not `does`.

Weak references are checked using `isweak` not `is_weak`.

The current module name is got by `__PACKAGE__`, not `__CLASS__`.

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

