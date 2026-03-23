```
terraform init -backend-config=".\..\az-demo\dev\virtual-networks\backend.tfvars" -reconfigure

terraform plan -var-file=".\..\az-demo\dev\virtual-networks\terraform.tfvars"
```