## FAQ

### The server created using IO::Socket::IP suddenly terminates.

That's probably because you forgot to ignore `SIGPIPE`.

```
Sys::Signal->signal(SIGNAL->SIGPIPE, Sys::Signal->SIG_IGN);
```
