Creating integrations for Consul Terraform Sync involves understanding Terraform and Terraform modules. This wiki is an aid to bridge Consul constructs with Terraform configuration language.

Below is a curated list of useful Terraform Learn tutorials to help you begin building a compatible module for Consul Terraform Sync.
* [Configuration Language](https://learn.hashicorp.com/collections/terraform/configuration-language)
  * [`local` value](https://learn.hashicorp.com/tutorials/terraform/locals)
  * [expressions](https://learn.hashicorp.com/tutorials/terraform/expressions?in=terraform/configuration-language)
  * [`for_each`](https://learn.hashicorp.com/tutorials/terraform/for-each?in=terraform/configuration-language)

## Variable Transformations

`var.services` is a required variable for compatible modules.

The variable below is the high level structure of `var.services`. A complete variable with all of the supported attributes can be found in the [variables.tf](https://github.com/hashicorp/consul-terraform-sync-template-module/blob/main/variables.tf) file in this template repository. It is a complex variable with nested attributes and may require transforming it to another data structure to better work with your module design and resources. View [common transformations](https://github.com/hashicorp/consul-terraform-sync-template-module/wiki/Services-Variable-Transformations) for ideas to use in your module.

```hcl
variable "services" {
  description = "Consul services monitored by Consul-Terraform-Sync"
  type = map(
    object({})
  )
}
```

## Module Development Testing

Testing Terraform is a challenge because it can create or change real infrastructure, and testing Terraform automation with Consul Terraform Sync introduces more complexity. A common method to test a module for Consul Terraform Sync is to simplify the environment to just Terraform.
