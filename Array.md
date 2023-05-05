## How to merge two arrays

```
use IntList;

my $array1 = [1, 2];
my $array2 = [3, 4];

my $list = IntList->new($array1);
for my $elem (@$array2) { $list->push($elem); }
my $merged_array = $list->to_array;
```
