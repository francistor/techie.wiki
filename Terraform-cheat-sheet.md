## Terraform Cheat Sheet

Basic Terraform configuration 

```hcl
terraform {
  required_providers {
    google = {
      source  = "hashicorp/google"
      version = "4.79.0"
    }
  }
}
```

Configuration of a provider

```hcl
provider "google" {
  credentials = file("../../../terraform-key.json")
  project     = "operating-spot-389516"
  region      = "europe-southwest1"
  zone        = "europe-southwest1-a"
}
```

Variable definition

```hcl
variable "http_port" {
    description = "web server port"
    type = number
    default = 8081
}
```

Types can be complex, such as `type = list(number)` and `default = [1, 2, 3]` or 

```hcl
type = object({
  name = string
  age = number
  tags = list(string)
  enabled = bool
})
default = {
  name = "value1"
  age = 100
  tags = ["a", "b"]
  enabled = true
}
```

You can set values for variables in environment, `using TF_VAR_<name>`, or passing in command line, as `-var "name=value"`.

Output variables 

```hcl
output "public_ip_address" {
    description = "the public ip address assigned to the instance"
    value = google_compute_instance.my_instance.network_interface.0.access_config.0.nat_ip
}
```

Defining resources. To crate a public IP, use `access_config {}`. Including metadata initialization script.

```hcl
resource "google_compute_instance" "my_instance" {
  name         = "my-instance"
  machine_type = "e2-micro"
  tags         = ["igor-replica"]
  boot_disk {
    auto_delete = true
    initialize_params {
      # Change to 22 LTS Minimum
      image = "projects/ubuntu-os-cloud/global/images/ubuntu-2204-jammy-v20230829"
      size  = 10
      type  = "pd-balanced"
    }
  }
  network_interface {
    network = google_compute_network.vpc_network.name
    access_config {
      // Ephemeral public IP
    }
  }

  metadata_startup_script = <<-EOF
    #!/bin/bash

    echo "do something here"
  EOF
}
```

Example of network creation and firwall rule

```hcl
resource "google_compute_network" "vpc_network" {
  name = "igor-network"
}

resource "google_compute_firewall" "igor" {
    name = "igor-firewall"
    network = google_compute_network.vpc_network.name

    allow {
        protocol = "tcp"
        ports = [var.http_port, "22"]
    }
    source_ranges = ["0.0.0.0/0"]
    target_tags = ["igor-replica"]
}

```

User data script 

```hcl

```



