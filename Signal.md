### How to set the PIPE signale to IGNORE

```
# Perl
$SIG{PIPE} = 'IGNORE';

# SPVM
use Sys::Signal;
use SYS::Signal::Constant as SIGNAL;

Sys::Signal->signal(SIGNAL->SIGPIPE, Sys::Signal->SIG_IGN);
```
