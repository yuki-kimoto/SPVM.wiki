This topic describes coding convension for the SPVM programming language.

If you follow these coding convension you receive the benefits of common consciousness and give it to others.

## Method Names

Lower case and snake case.

```
method foo_bar : void ();
```

## Field Names

Lower case and snake case.

```
has foo_bar : int;
```

## Class Variable Names

Upper case and snake case.

```
our $FOO_BAR : int;
```

If you use a class variable only in a method or a few methods and it is private one, it is good to use lower case.

```
our $my_re : Regex;

INIT {
  $my_re = Regex->new("[a-z]");
}

method foo : void () {
  
  my $string = "a";

  if ($my_re->match($string)) {

  }
}
```



