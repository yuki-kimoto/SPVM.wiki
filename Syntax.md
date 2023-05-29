## How to implement Perl `local` in SPVM

Use <a href="https://metacpan.org/pod/SPVM::Scope::Guard">SPVM::Scope::Guard</a>.

```
package MyClass;

# Perl
{
  my $nums = [1];
  local $nums->[0] = 2;

  # ...
}

# SPVM
use Scope::Guard;

{
  my $nums = [1];
  my $restore = [has nums : int[] = $nums, has old_number : int = $nums->[0]] Scope::Guard->new(method : void () {
    $self->{nums}[0] = $self->{old_number};
  });
  $nums->[0] = 2;

  # ...
}
```
