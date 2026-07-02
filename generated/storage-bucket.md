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
module "storage-bucket" {
  source = "git::https://github.com/ealebed/gcp-terraform-modules.git?ref=storage-bucket/v1.0.0"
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
| [google_storage_bucket.bucket](https://registry.terraform.io/providers/hashicorp/google/latest/docs/resources/storage_bucket) | resource |
| [google_storage_bucket_iam_member.bucket_iam](https://registry.terraform.io/providers/hashicorp/google/latest/docs/resources/storage_bucket_iam_member) | resource |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_bucket"></a> [bucket](#input\_bucket) | Cloud Storage bucket configuration | <pre>object({<br>    name                     = string<br>    location                 = string<br>    labels                   = optional(map(string), {})<br>    force_destroy            = optional(bool, false)<br>    iam_bindings             = optional(map(list(string)), {})<br>    public_access_prevention = optional(string, "enforced")<br>    storage_class            = optional(string)<br>    versioning               = optional(bool, false)<br>    hierarchical_namespace   = optional(bool, false)<br>    autoclass = optional(object({<br>      enabled                = optional(bool, false)<br>      terminal_storage_class = optional(string)<br>    }), {})<br>    cors = optional(list(object({<br>      origin          = optional(list(string))<br>      method          = optional(list(string))<br>      response_header = optional(list(string))<br>      max_age_seconds = optional(number)<br>    })), [])<br>    encryption = optional(object({<br>      default_kms_key_name = optional(string)<br>    }))<br>    lifecycle_rules = optional(list(object({<br>      action = object({<br>        type          = string<br>        storage_class = optional(string)<br>      })<br>      condition = object({<br>        age                        = optional(number)<br>        send_age_if_zero           = optional(bool)<br>        created_before             = optional(string)<br>        with_state                 = optional(string)<br>        is_live                    = optional(bool)<br>        matches_storage_class      = optional(string)<br>        matches_prefix             = optional(string)<br>        matches_suffix             = optional(string)<br>        num_newer_versions         = optional(number)<br>        custom_time_before         = optional(string)<br>        days_since_custom_time     = optional(number)<br>        days_since_noncurrent_time = optional(number)<br>        noncurrent_time_before     = optional(string)<br>      })<br>    })), [])<br>    logging = optional(object({<br>      log_bucket        = string<br>      log_object_prefix = optional(string)<br>    }))<br>    retention_policy = optional(object({<br>      retention_period = number<br>      is_locked        = optional(bool, false)<br>    }))<br>    soft_delete_policy = optional(object({<br>      retention_duration_seconds = optional(number)<br>    }), {})<br>    website = optional(object({<br>      enabled          = optional(bool, false)<br>      main_page_suffix = optional(string, "index.html")<br>      not_found_page   = optional(string, "index.html")<br>    }), {})<br>  })</pre> | n/a | yes |
| <a name="input_project"></a> [project](#input\_project) | Google Cloud project ID | `string` | n/a | yes |
| <a name="input_iam_bindings"></a> [iam\_bindings](#input\_iam\_bindings) | IAM bindings applied to the bucket in addition to bucket.iam\_bindings | `map(list(string))` | `{}` | no |
| <a name="input_labels"></a> [labels](#input\_labels) | Labels applied to the bucket; bucket.labels take precedence | `map(string)` | `{}` | no |

## Outputs

| Name | Description |
|------|-------------|
| <a name="output_bucket"></a> [bucket](#output\_bucket) | Resource attributes of the Cloud Storage bucket |
| <a name="output_name"></a> [name](#output\_name) | Name of the Cloud Storage bucket |
| <a name="output_self_link"></a> [self\_link](#output\_self\_link) | URI of the Cloud Storage bucket |
| <a name="output_url"></a> [url](#output\_url) | Base URL of the Cloud Storage bucket |
<!-- END_TF_DOCS -->
<!-- END DOCS -->


# Changelog
<!-- CHANGELOG MARKER -->
## v1.0.0 (2026-07-02)
* PR [#4](https://github.com/ealebed/gcp-terraform-modules/pull/4) - test trigger to build module
```
Initial version of Google Cloud Storage bucket
```

