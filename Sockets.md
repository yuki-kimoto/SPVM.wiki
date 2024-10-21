## FAQ

### The server created using IO::Socket::IP suddenly terminates.

That's probably because you forgot to ignore `SIGPIPE`.

```
Sys::Signal->signal(SIGNAL->SIGPIPE, Sys::Signal->SIG_IGN);
```

See also the following topic.

https://stackoverflow.com/questions/108183/how-to-prevent-sigpipes-or-handle-them-properly