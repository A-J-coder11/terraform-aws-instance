# AWS ec2 instance
you can create ec2 instance in joindevops using this module

## Inputs
* ami_id (optional) - AMI ID that need to be used by instance. Default is Devops-practice i.e ami - ami-09c813fb71547fc4f
* instance_type (optional) - Instance type to be used by instance. valid values are t3.micro, t3.small, t3.medium, Default is t3.micro
* sg_ids (Required) - A list of Security group ids to attach instance
* tags (required) - A map of tags to be associated with instance


## outputs
* public_ip - public IP of the instance created
* private_ip - private IP of the instance created
* instance_id - Instance ID  of the instance created