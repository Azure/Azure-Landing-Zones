---
title: 18 - Customize Log Analytics workspace retention
geekdocCollapseSection: true
weight: 18
---

The platform landing zone starter module supports configuring the default analytics retention of its management Log Analytics workspace through `management_resource_settings`. This option applies when management resources are enabled and the workspace is managed by the starter module.

## Update the platform configuration file

1. Open your `platform-landing-zone.tfvars` file.
1. Locate the existing `management_resource_settings` block.
1. Add or update the following line **inside** that block. Keep the other settings in the block unchanged.

    ```terraform
    log_analytics_workspace_retention_in_days = 90
    ```

1. Replace the example value with the retention period required by your organization, taking into account the workspace SKU and applicable retention limits.
1. Save the file and review the Terraform plan produced by your normal deployment workflow. Check that the expected retention setting changes and there are no unintended resource replacements or other changes before approving deployment.

The starter module exposes this value in [variables.management.tf](https://github.com/Azure/alz-terraform-accelerator/blob/main/templates/platform_landing_zone/variables.management.tf) and passes it to the [management resources module](https://github.com/Azure/alz-terraform-accelerator/blob/main/templates/platform_landing_zone/main.management.resources.tf).

{{< hint type=warning >}}
Before reducing retention on an existing workspace, check your security investigations, regulatory obligations and data preservation requirements. Data older than the new retention period may eventually be removed. Increasing retention may incur additional charges.
{{< /hint >}}

## Verify the setting

After an approved deployment, open the management Log Analytics workspace in the Azure portal and review **Usage and estimated costs > Data Retention**. Check the retention settings of individual security and audit tables as well.

The workspace setting defines default analytics retention. Tables with an explicit retention override are not updated by this setting, and long-term retention is configured separately at table level. See [Manage data retention in a Log Analytics workspace](https://learn.microsoft.com/azure/azure-monitor/logs/data-retention-configure) for the behavior, limits and pricing considerations.
