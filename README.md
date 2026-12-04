# RBAC-AZURE
```

USER1="user1@<YOUR_DOMAIN>"
USER2="user2@<YOUR_DOMAIN>"
RG_NAME="<RESOURCE_GROUP_NAME>"
SUB_ID=$(az account show --query id --output tsv)

echo "USER1: $USER1"
echo "USER2: $USER2"

cat <<EOF > custom-role.json
{
  "Name": "StorageReadRestartVM",
  "IsCustom": true,
  "Description": "Read resources and storage accounts, and restart virtual machines.",
  "Actions": [
    "*/read",
    "Microsoft.Compute/virtualMachines/restart/action"
  ],
  "NotActions": [],
  "AssignableScopes": [
    "/subscriptions/$SUB_ID"
  ]
}
EOF

az role definition create --role-definition @custom-role.json



# Assign custom role to user1
az role assignment create \
  --assignee "$USER1" \
  --role "StorageReadRestartVM" \
  --scope "/subscriptions/$SUB_ID/resourceGroups/$RG_NAME"

# Assign built-in Reader role to user2 for comparison
az role assignment create \
  --assignee "$USER2" \
  --role "Reader" \
  --scope "/subscriptions/$SUB_ID/resourceGroups/$RG_NAME"


Sign in as user1

# Allowed for user1: read storage accounts
az storage account list --resource-group "$RG_NAME" --output table

# Allowed for user1: restart VM
az vm restart --resource-group "$RG_NAME" --name "<VM_NAME>"

# Blocked for user1: deallocate VM
az vm deallocate --resource-group "$RG_NAME" --name "<VM_NAME>"


```
