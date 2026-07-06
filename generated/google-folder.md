<!--
Replace this comment with an introduction about the module!
Text and markdown up here will be preserved over time,
while the rest of the wiki page is generated from the release process.
-->
<!-- WARNING: Sections below this comment will be replaced and/or added to automatically. -->

<!-- BEGIN DOCS -->
# Module Location
To use this module in your Terraform, use the below source value.
```hcl
module "google-folder" {
  source = "git::https://github.com/ealebed/gcp-terraform-modules.git?ref=google-folder/v1.0.0"
  # also any inputs for the module (see below)
}
```
# Module Attributes

<!-- BEGIN_TF_DOCS -->
## Requirements

| Name | Version |
|------|---------|
| <a name="requirement_terraform"></a> [terraform](#requirement\_terraform) | >= 1.14.0 |
| <a name="requirement_google"></a> [google](#requirement\_google) | ~> 7.0 |

## Providers

| Name | Version |
|------|---------|
| <a name="provider_google"></a> [google](#provider\_google) | ~> 7.0 |

## Modules

| Name | Source | Version |
|------|--------|---------|
| <a name="module_org_policy"></a> [org\_policy](#module\_org\_policy) | terraform-google-modules/org-policy/google//modules/org_policy_v2 | ~> 7.2 |
| <a name="module_tag_assignment"></a> [tag\_assignment](#module\_tag\_assignment) | git::https://github.com/ealebed/gcp-terraform-modules.git | google-tag-assignment/v1.0.0 |

## Resources

| Name | Type |
|------|------|
| [google_folder.folder](https://registry.terraform.io/providers/hashicorp/google/latest/docs/resources/folder) | resource |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_display_name"></a> [display\_name](#input\_display\_name) | Display name of the Google Cloud folder | `string` | n/a | yes |
| <a name="input_parent"></a> [parent](#input\_parent) | Parent resource name (organizations/ORG\_ID or folders/FOLDER\_ID) | `string` | n/a | yes |
| <a name="input_assigned_tags"></a> [assigned\_tags](#input\_assigned\_tags) | Tags to assign in PARENT:KEY\_SHORT\_NAME:VALUE\_SHORT\_NAME format (for example, organizations/123456789:environment:production) | `list(string)` | `[]` | no |
| <a name="input_deletion_protection"></a> [deletion\_protection](#input\_deletion\_protection) | Whether Terraform will be prevented from destroying the folder | `bool` | `true` | no |
| <a name="input_org_policies"></a> [org\_policies](#input\_org\_policies) | Organization policies to apply at the folder level | <pre>list(object({<br>    type       = string<br>    constraint = string<br>    enforced   = optional(bool, false)<br>    allowed    = optional(list(string), [])<br>    denied     = optional(list(string), [])<br>  }))</pre> | `[]` | no |

## Outputs

| Name | Description |
|------|-------------|
| <a name="output_folder_id"></a> [folder\_id](#output\_folder\_id) | Numeric ID of the Google Cloud folder |
| <a name="output_id"></a> [id](#output\_id) | Numeric ID of the Google Cloud folder |
| <a name="output_name"></a> [name](#output\_name) | Resource name of the Google Cloud folder (folders/FOLDER\_ID) |
<!-- END_TF_DOCS -->
<!-- END DOCS -->


# Changelog
<!-- CHANGELOG MARKER -->
## v1.0.0 (2026-07-06)
* PR [#6](https://github.com/ealebed/gcp-terraform-modules/pull/6) - initial version on google-folder module
```
Initial version on google-folder module
```

