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
module "google-tag-assignment" {
  source = "git::https://github.com/ealebed/gcp-terraform-modules.git?ref=google-tag-assignment/v1.0.0"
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

No modules.

## Resources

| Name | Type |
|------|------|
| [google_tags_location_tag_binding.location_tag_binding](https://registry.terraform.io/providers/hashicorp/google/latest/docs/resources/tags_location_tag_binding) | resource |
| [google_tags_tag_binding.tag_binding](https://registry.terraform.io/providers/hashicorp/google/latest/docs/resources/tags_tag_binding) | resource |
| [google_tags_tag_key.tag_key](https://registry.terraform.io/providers/hashicorp/google/latest/docs/data-sources/tags_tag_key) | data source |
| [google_tags_tag_value.tag_value](https://registry.terraform.io/providers/hashicorp/google/latest/docs/data-sources/tags_tag_value) | data source |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_parent"></a> [parent](#input\_parent) | Full Cloud Resource Manager resource name the tag is bound to (for example, //cloudresourcemanager.googleapis.com/folders/123456789) | `string` | n/a | yes |
| <a name="input_tag_value"></a> [tag\_value](#input\_tag\_value) | Tag to assign in PARENT:KEY\_SHORT\_NAME:VALUE\_SHORT\_NAME format (for example, organizations/123456789:environment:production) | `string` | n/a | yes |
| <a name="input_location"></a> [location](#input\_location) | Google Cloud region for non-global resource tag bindings; omit for global bindings | `string` | `null` | no |

## Outputs

| Name | Description |
|------|-------------|
| <a name="output_binding_name"></a> [binding\_name](#output\_binding\_name) | Name of the created tag binding |
| <a name="output_tag_value_id"></a> [tag\_value\_id](#output\_tag\_value\_id) | ID of the resolved tag value |
<!-- END_TF_DOCS -->
<!-- END DOCS -->


# Changelog
<!-- CHANGELOG MARKER -->
## v1.0.0 (2026-07-03)
* PR [#5](https://github.com/ealebed/gcp-terraform-modules/pull/5) - Initiall commit of google-tag-assignment module
```
Initial commit of google-tag-assignment module
```

