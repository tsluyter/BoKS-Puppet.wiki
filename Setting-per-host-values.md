Listen up, this is important!

As I've already remarked, you absolutely need to have Hiera on board to store your per-node configuration. The BoKS Puppet module does have default values for these parameters in params.pp, but these are NOT SECURE and should NOT be used. They are for smoke testing with tests/init.pp.