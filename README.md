# nixops4-tfproto

nixops4-tfproto lets [NixOps4](https://nixops.dev/) manage resources through providers written for [Terraform](https://www.terraform.io/) and [OpenTofu](https://opentofu.org/).
It is an adapter for their protocol and it translates a provider's schema into NixOps4 resource types.
It does not use the Terraform or OpenTofu command line tools or their state files.
