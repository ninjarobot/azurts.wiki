Welcome to the azurts wiki!

Example Azure input payload from Azure Alert
```json
{"schemaId":"Microsoft.Insights/LogAlert","data":{
  "SubscriptionId": "ed5a265b-8c15-4211-a592-abb76b1c86b9",
  "AlertRuleName": "Conveyor Worker Trace Errors",
  "SearchQuery": "traces\n| where severityLevel >= 1\n| project operation_Name, \n    message,\n    severityLevel,\n    customDimensions.[\"TenantID\"],\n    customDimensions.[\"PodName\"],\n    customDimensions.[\"SiteName\"],\n    customDimensions.[\"ResourceName\"],\n    customDimensions.[\"ResourceGroup\"],\n    customDimensions.[\"SubscriptionID\"],\n    customDimensions.[\"OrderID\"]",
  "SearchIntervalStartTimeUtc": "2019-10-08T02:41:22",
  "SearchIntervalEndtimeUtc": "2019-10-08T02:46:22",
  "AlertThresholdOperator": "Greater Than",
  "AlertThresholdValue": 0,
  "ResultCount": 32,
  "SearchIntervalInSeconds": 300,
  "LinkToSearchResults": "https://portal.azure.com#@945c199a-83a2-4e80-9f8c-5a91be5752dd/blade/Microsoft_OperationsManagementSuite_Workspace/AnalyticsBlade/initiator/AnalyticsShareLinkToQuery/isQueryEditorVisible/true/scope/%7B%22resources%22%3A%5B%7B%22resourceId%22%3A%22%2Fsubscriptions%2Fed5a265b-8c15-4211-a592-abb76b1c86b9%2FresourceGroups%2FVCF-lab-core%2Fproviders%2Fmicrosoft.insights%2Fcomponents%2Fconveyor-lab%22%7D%5D%7D/query/traces%0A%7C%20where%20severityLevel%20%3E%3D%201%0A%7C%20project%20operation_Name%2C%20%0A%20%20%20%20message%2C%0A%20%20%20%20severityLevel%2C%0A%20%20%20%20customDimensions.%5B%22TenantID%22%5D%2C%0A%20%20%20%20customDimensions.%5B%22PodName%22%5D%2C%0A%20%20%20%20customDimensions.%5B%22SiteName%22%5D%2C%0A%20%20%20%20customDimensions.%5B%22ResourceName%22%5D%2C%0A%20%20%20%20customDimensions.%5B%22ResourceGroup%22%5D%2C%0A%20%20%20%20customDimensions.%5B%22SubscriptionID%22%5D%2C%0A%20%20%20%20customDimensions.%5B%22OrderID%22%5D/isQuerybase64Compressed/false/timespanInIsoFormat/2019-10-08T02%3a41%3a22.0000000Z%2f2019-10-08T02%3a46%3a22.0000000Z",
  "Description": "Trace errors.",
  "Severity": "3",
  "SearchResult": {
    "tables": [
      {
        "name": "PrimaryResult",
        "columns": [
          {
            "name": "operation_Name",
            "type": "string"
          },
          {
            "name": "message",
            "type": "string"
          },
          {
            "name": "severityLevel",
            "type": "int"
          },
          {
            "name": "customDimensions_TenantID",
            "type": "dynamic"
          },
          {
            "name": "customDimensions_PodName",
            "type": "dynamic"
          },
          {
            "name": "customDimensions_SiteName",
            "type": "dynamic"
          },
          {
            "name": "customDimensions_ResourceName",
            "type": "dynamic"
          },
          {
            "name": "customDimensions_ResourceGroup",
            "type": "dynamic"
          },
          {
            "name": "customDimensions_SubscriptionID",
            "type": "dynamic"
          },
          {
            "name": "customDimensions_OrderID",
            "type": "dynamic"
          }
        ],
        "rows": [
          [
            "",
            "Polling for work orders at https://vmcp-preview.westus.azurecontainer.io/v1.11/pod/e51a30a5-dd05-2c98-aff2-5fc74b8791e4/work/order",
            1,
            null,
            null,
            null,
            null,
            null,
            null,
            null
          ],
          [
            "",
            "Found 0 orders to process.",
            1,
            null,
            null,
            null,
            null,
            null,
            null,
            null
          ],
          [
            "",
            "Polling for work orders at https://vmcp-staging.eastus.azurecontainer.io/v1.11/pod/1641cc52-7cd3-fa9f-fa2d-851644c176cb/work/order",
            1,
            null,
            null,
            null,
            null,
            null,
            null,
            null
          ],
          [
            "",
            "Found 0 orders to process.",
            1,
            null,
            null,
            null,
            null,
            null,
            null,
            null
          ],
          [
            "",
            "Polling for work orders at https://vmcp-preview.westus.azurecontainer.io/v1.11/pod/e51a30a5-dd05-2c98-aff2-5fc74b8791e4/work/order",
            1,
            null,
            null,
            null,
            null,
            null,
            null,
            null
          ],
          [
            "",
            "Found 0 orders to process.",
            1,
            null,
            null,
            null,
            null,
            null,
            null,
            null
          ],
          [
            "",
            "Polling for work orders at https://vmcp-staging.eastus.azurecontainer.io/v1.11/pod/1641cc52-7cd3-fa9f-fa2d-851644c176cb/work/order",
            1,
            null,
            null,
            null,
            null,
            null,
            null,
            null
          ],
          [
            "",
            "Found 0 orders to process.",
            1,
            null,
            null,
            null,
            null,
            null,
            null,
            null
          ],
          [
            "",
            "Polling for work orders at https://vmcp-preview.westus.azurecontainer.io/v1.11/pod/e51a30a5-dd05-2c98-aff2-5fc74b8791e4/work/order",
            1,
            null,
            null,
            null,
            null,
            null,
            null,
            null
          ],
          [
            "",
            "Found 0 orders to process.",
            1,
            null,
            null,
            null,
            null,
            null,
            null,
            null
          ],
          [
            "",
            "Polling for work orders at https://vmcp-staging.eastus.azurecontainer.io/v1.11/pod/1641cc52-7cd3-fa9f-fa2d-851644c176cb/work/order",
            1,
            null,
            null,
            null,
            null,
            null,
            null,
            null
          ],
          [
            "",
            "Found 0 orders to process.",
            1,
            null,
            null,
            null,
            null,
            null,
            null,
            null
          ],
          [
            "",
            "Polling for work orders at https://vmcp-preview.westus.azurecontainer.io/v1.11/pod/e51a30a5-dd05-2c98-aff2-5fc74b8791e4/work/order",
            1,
            null,
            null,
            null,
            null,
            null,
            null,
            null
          ],
          [
            "",
            "Found 0 orders to process.",
            1,
            null,
            null,
            null,
            null,
            null,
            null,
            null
          ],
          [
            "",
            "Polling for work orders at https://vmcp-staging.eastus.azurecontainer.io/v1.11/pod/1641cc52-7cd3-fa9f-fa2d-851644c176cb/work/order",
            1,
            null,
            null,
            null,
            null,
            null,
            null,
            null
          ],
          [
            "",
            "Found 0 orders to process.",
            1,
            null,
            null,
            null,
            null,
            null,
            null,
            null
          ],
          [
            "",
            "Polling for work orders at https://vmcp-preview.westus.azurecontainer.io/v1.11/pod/e51a30a5-dd05-2c98-aff2-5fc74b8791e4/work/order",
            1,
            null,
            null,
            null,
            null,
            null,
            null,
            null
          ],
          [
            "",
            "Found 0 orders to process.",
            1,
            null,
            null,
            null,
            null,
            null,
            null,
            null
          ],
          [
            "",
            "Polling for work orders at https://vmcp-staging.eastus.azurecontainer.io/v1.11/pod/1641cc52-7cd3-fa9f-fa2d-851644c176cb/work/order",
            1,
            null,
            null,
            null,
            null,
            null,
            null,
            null
          ],
          [
            "",
            "Found 0 orders to process.",
            1,
            null,
            null,
            null,
            null,
            null,
            null,
            null
          ],
          [
            "",
            "Polling for work orders at https://vmcp-preview.westus.azurecontainer.io/v1.11/pod/e51a30a5-dd05-2c98-aff2-5fc74b8791e4/work/order",
            1,
            null,
            null,
            null,
            null,
            null,
            null,
            null
          ],
          [
            "",
            "Found 0 orders to process.",
            1,
            null,
            null,
            null,
            null,
            null,
            null,
            null
          ],
          [
            "",
            "Polling for work orders at https://vmcp-staging.eastus.azurecontainer.io/v1.11/pod/1641cc52-7cd3-fa9f-fa2d-851644c176cb/work/order",
            1,
            null,
            null,
            null,
            null,
            null,
            null,
            null
          ],
          [
            "",
            "Found 0 orders to process.",
            1,
            null,
            null,
            null,
            null,
            null,
            null,
            null
          ],
          [
            "",
            "Polling for work orders at https://vmcp-preview.westus.azurecontainer.io/v1.11/pod/e51a30a5-dd05-2c98-aff2-5fc74b8791e4/work/order",
            1,
            null,
            null,
            null,
            null,
            null,
            null,
            null
          ],
          [
            "",
            "Found 0 orders to process.",
            1,
            null,
            null,
            null,
            null,
            null,
            null,
            null
          ],
          [
            "",
            "Polling for work orders at https://vmcp-staging.eastus.azurecontainer.io/v1.11/pod/1641cc52-7cd3-fa9f-fa2d-851644c176cb/work/order",
            1,
            null,
            null,
            null,
            null,
            null,
            null,
            null
          ],
          [
            "",
            "Found 0 orders to process.",
            1,
            null,
            null,
            null,
            null,
            null,
            null,
            null
          ],
          [
            "",
            "Polling for work orders at https://vmcp-preview.westus.azurecontainer.io/v1.11/pod/e51a30a5-dd05-2c98-aff2-5fc74b8791e4/work/order",
            1,
            null,
            null,
            null,
            null,
            null,
            null,
            null
          ],
          [
            "",
            "Found 0 orders to process.",
            1,
            null,
            null,
            null,
            null,
            null,
            null,
            null
          ],
          [
            "",
            "Polling for work orders at https://vmcp-staging.eastus.azurecontainer.io/v1.11/pod/1641cc52-7cd3-fa9f-fa2d-851644c176cb/work/order",
            1,
            null,
            null,
            null,
            null,
            null,
            null,
            null
          ],
          [
            "",
            "Found 0 orders to process.",
            1,
            null,
            null,
            null,
            null,
            null,
            null,
            null
          ]
        ]
      }
    ],
    "dataSources": [
      {
        "resourceId": "/subscriptions/ed5a265b-8c15-4211-a592-abb76b1c86b9/resourcegroups/vcf-lab-core/providers/microsoft.insights/components/conveyor-lab",
        "tables": [
          "traces"
        ]
      }
    ]
  },
  "ApplicationId": "0ccb5e8f-723c-44ee-ad27-7a9e8c8d116d",
  "AlertType": "Number of results"
}}
```