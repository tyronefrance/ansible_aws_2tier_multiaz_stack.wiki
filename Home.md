## PREREQUISITS
### AMAZON AWS RESOURCE LIMITS:
{code}
- 3 x EC2 Instances
- 4 x elastic ips
- 3 x nat gateways
- 1 x internet gateway
- 3 x private subnets
- 3 x public subnets
- 1 x elastic load balancer
{code}



AWS CLI:
└─╾ aws --version
aws-cli/1.16.198 Python/2.7.15+ Linux/4.15.0-52-generic botocore/1.12.188


ANSIBLE:
└─╾ ansible --version
ansible 2.8.2
  config file = /etc/ansible/ansible.cfg
  configured module search path = ['/root/.ansible/plugins/modules', '/usr/share/ansible/plugins/modules']
  ansible python module location = /usr/local/lib/python3.6/dist-packages/ansible
  executable location = /usr/local/bin/ansible
  python version = 3.6.8 (default, Jan 14 2019, 11:02:34) [GCC 8.0.1 20180414 (experimental) [trunk revision 259383]]

PYTHON:
└─╾ python3 --version
Python 3.6.8

└─╾ python --version
Python 2.7.15+




CLONE THE PROJECT TO YOUR MACHINE
----------------------------------
1.) Clone the SKY Project
cd /etc/ansible/
gitclone x.x.x.x.x.x


CREATE A PRODUCTION READY KEY WITH EC2 KEYPAIR
----------------------------------------------
1.) Connect AWS CLI to your AWS Environment
└─╾ aws configure
AWS Access Key ID [****************WLUQ]:
AWS Secret Access Key [****************Y1eJ]:
Default region name [None]: us-east-2
Default output format [None]: json

2.) You dont have to do this step but I have created a profile for this to easily switch between accounts. "ie: export AWS_PROFILE=sky-pro-multiaz"
~/.aws/config
[profile sky-pro-multiaz]
output = text
region = us-east-2

~/.aws/credentials
[sky-pro-multiaz]
aws_access_key_id = ****************WLUQ
aws_secret_access_key = ****************Y1eJ

3.) Create a New Primary Key Pair for you EC2 Instances
└─╾ aws ec2 --region=us-east-2 create-key-pair --key-name sky-production-key --query 'KeyMaterial' --output text > sky-production-key.pem

4.) Set the appropriate permissions on the new key
└─╾ chmod 400 /etc/ansible/sky/sky-production-key.pem

5.) You should now have a private key called "sky-production-key.pem"
└─╾ ll /etc/ansible/sky/sky-production-key.pem
-rw-r--r-- 1 root root 1675 Jul 25 17:03 /etc/ansible/sky/sky-production-key.pem

6.) Update the [aws_vars.yml] with the new key name. "note the key name not the key file.pem"
┌─[root@EXE-KUBECTL]─[/etc/ansible/sky]─[No cluster loaded]
└─╾ cat /etc/ansible/sky/aws_vars.yml | grep key
key_name: sky-production-key



PURCHASE A VALID DNS NAME FROM ROUTE53 WITHIN YOUR AWS ACCOUNT
----------------------------------------------------------------
1.) In my example I have purchased "stress-less-aws.co.uk"

2.) Take a note of the "hosted zone" and "hosted zone id" and add it to the [aws_vars.yml]
└─╾ cat /etc/ansible/sky/aws_vars.yml | grep zone
hosted_zone: "stress-less-aws.co.uk"
hosted_zone_id: "Z2WFU18RRR6ZW6"



REQUEST AND GENERATE A WEB CERTIFICATE FOR THE ALB HTTPS LISTENER:443
-----------------------------------------------------------------------
1.) Now we need an SSL certificate for us to use later when building out our stack
└─╾ aws acm request-certificate --domain-name stress-less-aws.co.uk --validation-method DNS --subject-alternative-names *.stress-less-aws.co.uk
{
    "CertificateArn": "arn:aws:acm:us-east-2:163373365077:certificate/456cd6c8-1db9-4212-9068-01648bc80701"
}

2.) Take a note of the certificate ARN and add it to the [aws_vars.yml]
└─╾ cat /etc/ansible/sky/aws_vars.yml | grep cert
cert_arn: "arn:aws:acm:us-east-2:163373365077:certificate/456cd6c8-1db9-4212-9068-01648bc80701"

3.) IMPORTANT - Dont forget to validate your certificate via DNS. If you browse to the AWS Certificate Manager Console you should see the certificate waiting to be validated there.
https://us-east-2.console.aws.amazon.com/acm/home?region=us-east-2

"The DNS record was written to your Route 53 hosted zone. It can take 30 minutes or longer for the changes to propagate and for AWS to validate the domain and issue the certificate."

For me the certificate took 16 minutes to be validated:
Requested at	2019-07-25T16:19:26UTC
Issued at	2019-07-25T16:35:42UTC




LETS INSPECT OUR PRE-DEFINED VARIABLES - [aws_vars.yml]
-------------------------------------------------------

We can define the parameters below to fully customize our stack. There are a few things to bare in mind. Earlier we created the ec2key pair (sky-production-key). 
- KeyPairs in AWS are not global. So if you choose a different region as per what I have defined "us-east-2" Then you will need to recreate a new key in that region.
- AMIs are not global. So if you choose a different region as per what I have defined "us-east-2" Then you will need to use another "Ubuntu 14.04 LTS" ami from that other region.

└─╾ cat /etc/ansible/sky/aws_vars.yml
####################################################
# Auther: Tyrone France                            #
# Creation date: 25/07/2019                        #
#                                                  #
# /etc/ansible/aws_vars.yml                        #
# -------------------------                        #
####################################################
instance_type: t2.nano
ami: ami-0986c2ac728528ac2  # Ubuntu 14.04 LTS
app_code_user: "ubuntu" # remote user
env: production
aws_region:     "us-east-2"
vpc_name:       "sky-production"
vpc_cidr_block: "10.0.0.0/16"
my_ip_range:          "194.75.63.98/32"
public_subnet_1_cidr:  "10.0.50.0/24"
public_subnet_2_cidr:  "10.0.51.0/24"
public_subnet_3_cidr:  "10.0.52.0/24"
private_subnet_1_cidr:  "10.0.0.0/24"
private_subnet_2_cidr:  "10.0.1.0/24"
private_subnet_3_cidr:  "10.0.2.0/24"
key_name: sky-production-key
hosted_zone: "stress-less-aws.co.uk"
hosted_zone_id: "Z2WFU18RRR6ZW6"
cert_arn: "arn:aws:acm:us-east-2:163373365077:certificate/456cd6c8-1db9-4212-9068-01648bc80701"
#STATE_RES_NAME: "${STATE_RES_NAME}"









LAUNCH GO GO GO
----------------
└─╾ ansible-playbook -v aws_stack.yml --private-key /etc/ansible/sky/sky-production-key.pem

PLAY RECAP ********************************************************************************************************
18.219.108.199             : ok=5    changed=3    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0
18.222.186.57              : ok=5    changed=3    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0
3.15.156.239               : ok=5    changed=3    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0
localhost                  : ok=37   changed=29   unreachable=0    failed=0    skipped=0    rescued=0    ignored=0




















export AWS_PROFILE=sky-pro-multiaz
export ANSIBLE_HOST_KEY_CHECKING=False