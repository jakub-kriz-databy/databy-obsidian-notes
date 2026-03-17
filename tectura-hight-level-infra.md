### The High-Level Architecture

1. **Fabric FAST (The Blueprints):** Provides the "Stages" (L0-L3). It separates the "high-privilege" work (setting up the Org) from "low-privilege" work (developers creating projects).
    
2. **Terragrunt (The Wrapper):** Handles the glue between these stages. It ensures that the "Project Factory" knows exactly which VPC to connect to without you hardcoding IDs.
    
3. **OpenTofu (The Engine):** Securely executes the plans. It handles the 270+ state files in a distributed, encrypted way.





infrastructure-live/
├── _common/               # Global Terragrunt settings (GCS state bucket configs)
├── modules/               # Git submodule of Google Cloud Fabric FAST modules
├── factories/             # THE SECRET SAUCE: YAML files defining your 270 projects
│   ├── internal-products/
│   │   ├── billing-app.yaml
│   │   └── inventory-service.yaml
│   ├── customer-facing/
│   │   └── public-api-prod.yaml
│   └── sandboxes/
│       └── dev-john-doe.yaml
└── environments/          # Terragrunt "Live" code
    ├── stage-0-bootstrap/ # Org-level setup (Billing, Orgs)
    ├── stage-1-resman/    # Folders & IAM for the 150 developers
    ├── stage-2-network/   # Shared VPCs, Firewalls, Cloud DNS
    └── stage-3-projects/  # THE PROJECT FACTORY: Loops over the YAML files above
        └── terragrunt.hcl
        