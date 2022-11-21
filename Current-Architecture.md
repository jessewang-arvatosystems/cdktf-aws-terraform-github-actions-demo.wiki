## Terraform Graph
![graph](https://github.com/jessewang-arvatosystems/cdktf-aws-terraform-github-actions-demo/blob/main/graph.svg)
## Terraform Resource List
```
aws_subnet.vpc-demo_subnet_9E5EBFD2
aws_vpc.vpc-demo_vpc_1038F0A3
```
## Terraform Resources
```
# aws_subnet.vpc-demo_subnet_9E5EBFD2:
resource "aws_subnet" "vpc-demo_subnet_9E5EBFD2" {
    arn                                            = "arn:aws:ec2:us-east-1:791437181286:subnet/subnet-064a81818b38f093b"
    assign_ipv6_address_on_creation                = false
    availability_zone                              = "us-east-1e"
    availability_zone_id                           = "use1-az3"
    cidr_block                                     = "10.0.1.0/24"
    enable_dns64                                   = false
    enable_resource_name_dns_a_record_on_launch    = false
    enable_resource_name_dns_aaaa_record_on_launch = false
    id                                             = "subnet-064a81818b38f093b"
    ipv6_native                                    = false
    map_customer_owned_ip_on_launch                = false
    map_public_ip_on_launch                        = false
    owner_id                                       = "791437181286"
    private_dns_hostname_type_on_launch            = "ip-name"
    tags                                           = {
        "Creator" = "subnet cdktf example 3"
        "Name"    = "subnet cdktf example 3"
    }
    tags_all                                       = {
        "Creator" = "subnet cdktf example 3"
        "Name"    = "subnet cdktf example 3"
    }
    vpc_id                                         = "vpc-069b7a39bb623c348"
}

# aws_vpc.vpc-demo_vpc_1038F0A3:
resource "aws_vpc" "vpc-demo_vpc_1038F0A3" {
    arn                                  = "arn:aws:ec2:us-east-1:791437181286:vpc/vpc-069b7a39bb623c348"
    assign_generated_ipv6_cidr_block     = false
    cidr_block                           = "10.0.0.0/16"
    default_network_acl_id               = "acl-0114cdd610232de4b"
    default_route_table_id               = "rtb-000257554729ac0b3"
    default_security_group_id            = "sg-0fd4a0032b8fca4ae"
    dhcp_options_id                      = "dopt-09a87a95c5398929c"
    enable_classiclink                   = false
    enable_classiclink_dns_support       = false
    enable_dns_hostnames                 = false
    enable_dns_support                   = true
    enable_network_address_usage_metrics = false
    id                                   = "vpc-069b7a39bb623c348"
    instance_tenancy                     = "default"
    ipv6_netmask_length                  = 0
    main_route_table_id                  = "rtb-000257554729ac0b3"
    owner_id                             = "791437181286"
    tags                                 = {
        "Creator" = "vpc cdktf example 3"
        "Name"    = "vpc cdktf example 3"
    }
    tags_all                             = {
        "Creator" = "vpc cdktf example 3"
        "Name"    = "vpc cdktf example 3"
    }
}
```
