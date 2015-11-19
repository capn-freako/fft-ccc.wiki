## Instant Gratification

In order to get started immediately, follow these instructions:

1. If you haven't already, download, install and test _Stack_ by following the directions here:  
[Stack downloading and installation instructions](https://github.com/commercialhaskell/stack#how-to-install)  
and then executing the following command:  

  ````
  $ stack --version  
  Version 0.1.3.1, Git revision 908b04205e6f436d4a5f420b1c6c646ed2b804d7
  ````

1. Create your own fork of the [_fft-ccc_ project](https://github.com/capn-freako/fft-ccc) on GitHub. ([Help me.](https://help.github.com/articles/fork-a-repo/))  
![GitHub screen shot](https://github.com/capn-freako/treeviz/blob/master/wiki_images/fork_help.png)
1. Clone your new fork of the fft-ccc project to your working machine:
  1. Select your preferred URI type:  
![URI type selector](https://github.com/capn-freako/treeviz/blob/master/wiki_images/uri_help.png)
  1. Copy the URI for your new fork:  
![Clone copy](https://github.com/capn-freako/treeviz/blob/master/wiki_images/clone_help.png)
  1. From a command prompt on your working machine, type:  
  `git clone <your paste command> <RETURN>`

1. Move into your newly created _fft-ccc_ directory:  
`cd fft-ccc`

1. Populate the _netlist_ folder, which is configured as a Git _submodule_:  
`git submodule update --init netlist`

1. Get the correct version of GHC installed:  
(This won't perturb anything about your existing GHC installation.
It is a project-specific action.)  
`stack setup`

1. Build the project:  
`stack build`

1. Test the just built executable:  
````
$ stack exec fft-ccc
=== prop_fft_test_N2 from src/fft-ccc.hs:135 ===
+++ OK, passed 100 tests.

=== prop_fft_test_N3 from src/fft-ccc.hs:139 ===
+++ OK, passed 100 tests.

=== prop_fft_test_N4 from src/fft-ccc.hs:143 ===
+++ OK, passed 100 tests.

=== prop_fft_test_N5 from src/fft-ccc.hs:147 ===
+++ OK, passed 100 tests.
````

## General Information, Background, and Philosophy
(Stay tuned.)

## Other Sources of Information
* [Intro to Stack](http://seanhess.github.io/2015/08/04/practical-haskell-getting-started.html)
