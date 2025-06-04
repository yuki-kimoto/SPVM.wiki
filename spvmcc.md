## spvmcc Debugging in The SPVM Repository

If you got segmentation fault from C<spvmcc> command, you can debug it in the SPVM repository.

```
# Original command
spvmcc -o t/.spvm_build/spvm-engine -I lib/SPVM -I t/lib/SPVM t/lib/SPVM/Engine.spvm && t/.spvm_build/spvm-engine
```

You change your current directory to the `SPVM` repository.

```
cd SPVM
```

And change the original command to the following one.

```
Perl Makeifle.PL

make && perl -Mblib blib/script/spvmcc -o ../SPVM-Eg/t/.spvm_build/spvm-engine -I ../SPVM-Eg/lib/SPVM -I ../SPVM-Eg/t/lib/SPVM ../SPVM-Eg/t/lib/SPVM/Engine.spvm && ../SPVM-Eg/t/.spvm_build/spvm-engine
```

## How to dump resource information

See [[Config]] "How to dump resource information".

## FAQ

### Why does the spvmcc command require library linking and resource loading when generating an executable file?

When generating an executable file using the spvmcc command, if you are using classes that depend on resources or libraries, you must specify them in the configuration file.

```
my $config = SPVM::Builder::Config::Exe->new;

# my @libs = ("foo", "bar");
# $config->add_lib(@libs);

$config->use_resource('Resource::SocketUtil');

$config;
```

When running a program using the ``spvm`` command, the native functions in each class is compiled and linked to a shared library (.so, .dll) and they are safely isolated. Duplicated loadings of libraries and resources are permitted.

However, when running using ``spvmcc`` command, since a single executable file is generated, they are not safely isolated. If there are duplicated loadings of libraries and resources, object file collisions will occur.

For this reason, when generating an executable file using spvmcc command, you must manually write loadings of libraries and resources.

Examples:

``myapp.config``

```
my $config = SPVM::Builder::Config::Exe->new;

$config->cc('gcc');

if ($^O eq 'MSWin32') {
  $config->add_static_lib('stdc++', 'winpthread', 'gcc');
}
else {
  $config->add_lib('stdc++');
}

$config->add_ldflag('-pthread');

$config->use_resource('Resource::SocketUtil');

$config;
```

If you want to know dependent resources, use the following command.

```
spvmdeps --resource-info myapp.spvm
```
