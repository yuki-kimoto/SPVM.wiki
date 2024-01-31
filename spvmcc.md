# spvmcc Debugging in The SPVM Repository

If you got segmentation fault from C<spvmcc> command, you can debug it in the SPVM repository.

```
# Original command
spvmcc -o t/.spvm_build/spvm-engine -c t/spvm-engine.config -I lib/SPVM -I t/lib/SPVM Engine && t/.spvm_build/spvm-engine
```

You change your current directory to the `SPVM` repository.

```
cd SPVM
```

And change the original command to the following one.

```
Perl Makeifle.PL

make && perl -Mblib blib/script/spvmcc -o ../SPVM-Eg/t/.spvm_build/spvm-engine -c ../SPVM-Eg/t/spvm-engine.config -I ../SPVM-Eg/lib/SPVM -I ../SPVM-Eg/t/lib/SPVM Engine && ../SPVM-Eg/t/.spvm_build/spvm-engine
```
