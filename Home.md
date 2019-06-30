Welcome to the scuttle6 wiki!

## Reserve IPv6 subnet using Tunnelbroker and delegate reverse DNS
https://tunnelbroker.net/tunnel_detail.php

## Using AWS CLI to update PTR records
aws route53 change-resource-record-sets --hosted-zone-id "Z1RF15IWY5WALU" --change-batch file://.\update-dns.json

```json
{
  "Comment": "Update PTR over API",
  "Changes": [
    {
      "Action": "UPSERT",
      "ResourceRecordSet": {
        "Name": "a.b.c.d.ip6.arpa.",
        "Type": "PTR",
        "TTL": 60,
        "ResourceRecords": [
          {
            "Value": "Test\"quoted \"string"
          }
        ]
      }
    }
  ]
}
```