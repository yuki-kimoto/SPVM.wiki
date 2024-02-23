# Makefile.PL

## Failing "perl Makefile.PL"

### Can't find the config file

```
The config file "lib/SPVM/Eg/CSS/Box.config" can't be parsed: Can't find the config file "SPVM/Eg/CSS/Box/Resource.config" in (C:/msys64/mingw64/lib/perl5/site_perl/5.32.1/MSWin32-x64-multi-thread C:/msys64/mingw64/lib/perl5/site_perl/5.32.1 C:/msys64/mingw64/lib/perl5/site_perl/5.32.1/MSWin32-x64-multi-thread C:/msys64/mingw64/lib/perl5/site_perl/5.32.1 C:/msys64/mingw64/lib/perl5/site_perl C:/msys64/mingw64/lib/perl5/vendor_perl C:/msys64/mingw64/lib/perl5/core_perl) at C:/msys64/mingw64/lib/perl5/site_perl/5.32.1/SPVM/Builder/Util.pm line 589.
        SPVM::Builder::Util::get_config_file_from_class_name("Eg::CSS::Box::Resource", undef) called at C:/msys64/mingw64/lib/perl5/site_perl/5.32.1/SPVM/Builder/Config.pm line 779
        SPVM::Builder::Config::use_resource(SPVM::Builder::Config=HASH(0x26945b5d800), "Eg::CSS::Box::Resource") called at C:\msys64\home\kimot\labo\modules\SPVM-Eg\lib\SPVM\Eg\CSS\Box.config line 8
        require C:\msys64\home\kimot\labo\modules\SPVM-Eg\lib\SPVM\Eg\CSS\Box.config called at C:/msys64/mingw64/lib/perl5/site_perl/5.32.1/SPVM/Builder/Config.pm line 705
        SPVM::Builder::Config::load_config("SPVM::Builder::Config", "lib/SPVM/Eg/CSS/Box.config") called at C:/msys64/mingw64/lib/perl5/site_perl/5.32.1/SPVM/Builder/Util.pm line 473
        SPVM::Builder::Util::create_make_rule("Eg::CSS::Box", "native") called at C:/msys64/mingw64/lib/perl5/site_perl/5.32.1/SPVM/Builder/Util.pm line 430
        SPVM::Builder::Util::create_make_rule_native("Eg::CSS::Box") called at C:/msys64/mingw64/lib/perl5/site_perl/5.32.1/SPVM/Builder/Util/API.pm line 7
        SPVM::Builder::Util::API::create_make_rule_native("Eg::CSS::Box") called at Makefile.PL line 65
```

You have `Eg::CSS::Box::Resource` in `lib/Eg/CSS/Box/Resource.config` in this example.

Add "lib" to module searching directory.

```
sub MY::postamble {

  my $make_rule = '';
  
  unless ($no_build_spvm_modules) {
    require SPVM::Builder::Util::API;
    
    # Add "lib" to module searching directory
    local @INC = @INC;
    unshift @INC, 'lib';
    
    $make_rule .= SPVM::Builder::Util::API::create_make_rule_native('Eg::CSS::Box');
    
  }
  
  return $make_rule;
}

```

(Add the following comment at 2024-02-23)

This @INC adding code is output to Makefile.PL in recent versions of the spvmdist command.
