A complex tutorial.

## Complex Type

Complex Type is Complex\_2f for complex float and Complex\_2d for complex double.

Complex\_2f and Complex\_2d is &lt;a href="/language.html#language-type-multi-numeric">Multi Numeric Type&lt;/a>. This is allocated on Method Call Stack.

This is not Object Type which is allocated on Heap Memory.

See &lt;a href="https://github.com/yuki-kimoto/SPVM/tree/master/examples/matrix">SPVM Complex Examples&lt;/a> at first.

### Complex\_2f

```
use Complex_2f;

my $z : Complex_2f;
$z->{re} = 1.5f;
$z->{im} = 1.7f;
```

### Complex\_2d

```
use Complex_2d;

my $z : Complex_2d;
$z->{re} = 1.5;
$z->{im} = 1.7;
```

## New Complex Functions

New Complex functions

```
use Math;

# Complex_2f
my $z = Math->complexf(1.5f, 1.7f);

# Complex_2d
my $z = Math->complex(1.5, 1.7);
```

## Complex Operation

### float Complex Addition, Subtract, Multiply, Scalar Multiply, Division

float Complex Addition, Subtract, Multiply, Scalar Multiply, Division.

```
use Math;

my $z1 = Math->complexf(1.5f, 1.7f);
my $z2 = Math->complexf(2.5f, 2.7f);

# Addition
my $z_add = Math->caddf($z1, $z2);

# Subtract
my $z_method = Math->csubf($z1, $z2);

# Multiply
my $z_mul = Math->cmulf($z1, $z2);

# Scalar Multiply
my $z_scamul = Math->cscamulf(3, $z2);

# Division
my $z_div = Math->cdivf($z1, $z2);
```

### double Complex Addition, Subtract, Multiply, Scalar Multiply, Division

```
use Math;

my $z1 = Math->complex(1.5, 1.7);
my $z2 = Math->complex(2.5, 2.7);

# Addition
my $z_add = Math->cadd($z1, $z2);

# Subtract
my $z_method = Math->csub($z1, $z2);

# Multiply
my $z_mul = Math->cmul($z1, $z2);

# Scalar Multiply
my $z_scamul = Math->cscamul(3, $z2);

# Division
my $z_div = Math->cdiv($z1, $z2);
```

## Trigonometric functions

Trigonometric functions.

### float Trigonometric functions

float Trigonometric functions.

```
use Math;

my $z = Math->complexf(1.5f, 1.7f);

# Addition
my $z_sin = Math->csinf($z);

# Subtract
my $z_cos = Math->ccosf($z);

# Multiply
my $z_tan = Math->ctanf($z);
```

### double Trigonometric functions

double Trigonometric functions.

```
use Math;

my $z = Math->complex(1.5, 1.7);

# Addition
my $z_sin = Math->csin($z);

# Subtract
my $z_cos = Math->ccos($z);

# Multiply
my $z_tan = Math->ctan($z);
```

See Math for more complex functions

## Complex Array

SPVM Array of Complex has values arranged in contiguous memory areas.

### Complex\_2f\[\]

```
use Complex_2f;

my $zs = new Complex_2f[100];

for (my $i = 0; $i < @$zs; $i++) {
  my $z = $zs->[$i];
  $z->{re} = 1.5f;
  $z->{im} = 1.7f;
}
```

### Complex\_2d

```
use Complex_2d;

my $zs = new Complex_2d[100];

for (my $i = 0; $i < @$zs; $i++) {
  my $z = $zs->[$i];
  $z->{re} = 1.5;
  $z->{im} = 1.7;
}
```

## Call complex function from Perl

Calls complex function from Perl. Argument is passed and return value is return.

```
use SPVM 'MyComplex';

my $z1 = {re => 1.7, im => 2.7};
my $z2 = {re => 7.5, im => 2.5};

my $z_ret = SPVM::MyComplex->complex_call_from_perl($z1, $z2);

print "($z_ret->{re}, $z_ret->{im})\n";
```

