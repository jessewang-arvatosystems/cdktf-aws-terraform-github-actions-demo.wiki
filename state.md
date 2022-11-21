![graph](https://github.com/jessewang-arvatosystems/cdktf-aws-terraform-github-actions-demo/blob/main/graph.svg)
```
aws_subnet.vpc-demo_subnet_9E5EBFD2
aws_vpc.vpc-demo_vpc_1038F0A3
```
```
[0m# aws_subnet.vpc-demo_subnet_9E5EBFD2:
resource "aws_subnet" "vpc-demo_subnet_9E5EBFD2" {
    [1m[0marn[0m[0m                                            = "arn:aws:ec2:us-east-1:791437181286:subnet/subnet-064a81818b38f093b"
    [1m[0massign_ipv6_address_on_creation[0m[0m                = false
    [1m[0mavailability_zone[0m[0m                              = "us-east-1e"
    [1m[0mavailability_zone_id[0m[0m                           = "use1-az3"
    [1m[0mcidr_block[0m[0m                                     = "10.0.1.0/24"
    [1m[0menable_dns64[0m[0m                                   = false
    [1m[0menable_resource_name_dns_a_record_on_launch[0m[0m    = false
    [1m[0menable_resource_name_dns_aaaa_record_on_launch[0m[0m = false
    [1m[0mid[0m[0m                                             = "subnet-064a81818b38f093b"
    [1m[0mipv6_native[0m[0m                                    = false
    [1m[0mmap_customer_owned_ip_on_launch[0m[0m                = false
    [1m[0mmap_public_ip_on_launch[0m[0m                        = false
    [1m[0mowner_id[0m[0m                                       = "791437181286"
    [1m[0mprivate_dns_hostname_type_on_launch[0m[0m            = "ip-name"
    [1m[0mtags[0m[0m                                           = {
        "Creator" = "subnet cdktf example 3"
        "Name"    = "subnet cdktf example 3"
    }
    [1m[0mtags_all[0m[0m                                       = {
        "Creator" = "subnet cdktf example 3"
        "Name"    = "subnet cdktf example 3"
    }
    [1m[0mvpc_id[0m[0m                                         = "vpc-069b7a39bb623c348"
}

# aws_vpc.vpc-demo_vpc_1038F0A3:
resource "aws_vpc" "vpc-demo_vpc_1038F0A3" {
    [1m[0marn[0m[0m                                  = "arn:aws:ec2:us-east-1:791437181286:vpc/vpc-069b7a39bb623c348"
    [1m[0massign_generated_ipv6_cidr_block[0m[0m     = false
    [1m[0mcidr_block[0m[0m                           = "10.0.0.0/16"
    [1m[0mdefault_network_acl_id[0m[0m               = "acl-0114cdd610232de4b"
    [1m[0mdefault_route_table_id[0m[0m               = "rtb-000257554729ac0b3"
    [1m[0mdefault_security_group_id[0m[0m            = "sg-0fd4a0032b8fca4ae"
    [1m[0mdhcp_options_id[0m[0m                      = "dopt-09a87a95c5398929c"
    [1m[0menable_classiclink[0m[0m                   = false
    [1m[0menable_classiclink_dns_support[0m[0m       = false
    [1m[0menable_dns_hostnames[0m[0m                 = false
    [1m[0menable_dns_support[0m[0m                   = true
    [1m[0menable_network_address_usage_metrics[0m[0m = false
    [1m[0mid[0m[0m                                   = "vpc-069b7a39bb623c348"
    [1m[0minstance_tenancy[0m[0m                     = "default"
    [1m[0mipv6_netmask_length[0m[0m                  = 0
    [1m[0mmain_route_table_id[0m[0m                  = "rtb-000257554729ac0b3"
    [1m[0mowner_id[0m[0m                             = "791437181286"
    [1m[0mtags[0m[0m                                 = {
        "Creator" = "vpc cdktf example 3"
        "Name"    = "vpc cdktf example 3"
    }
    [1m[0mtags_all[0m[0m                             = {
        "Creator" = "vpc cdktf example 3"
        "Name"    = "vpc cdktf example 3"
    }
}[0m[0m
```
