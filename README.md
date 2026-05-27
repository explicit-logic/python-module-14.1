# Module 14 - Automation with Python

This repository contains a demo project created as part of my **DevOps studies** in the [TechWorld with Nana – DevOps Bootcamp](https://www.techworld-with-nana.com/devops-bootcamp).

**Demo Project:** Health Check: EC2 Status Checks

**Technologies used:** Python, Boto3, AWS, Terraform

**Project Description:**

- Create EC2 Instances with Terraform
- Write a Python script that fetches statuses of EC2 Instances and prints to the console
- Extend the Python script to continuously check the status of EC2 Instances in a specific interval

---

## Prerequisites

Run
```shell
uv sync
```

Create `~/.aws/credentials`:

```conf
[default]
aws_access_key_id = AKIA...
aws_secret_access_key = ...
```

And `~/.aws/config`:

```conf
[default]
region = us-east-1
```

Create terraform vars file:

```sh
cp terraform.tfvars.example terraform.tfvars
```
---

### Create EC2 Instances with Terraform

1. Init terraform

```sh
terraform init
```


2. Apply terraform
```sh
terraform plan
terraform apply --auto-approve
```

![](./images/tf-apply.png)

![](./images/instances.png)

### Write a Python script that fetches statuses of EC2 Instances and prints to the console

**Option 1**

```python
import boto3

ec2_client = boto3.client('ec2', region_name="eu-west-3")
reservations = ec2_client.describe_instances()

for reservation in reservations['Reservations']:
  instances = reservation['Instances']
  for instance in instances:
    print(f"Instance {instance['InstanceId']} is {instance['State']['Name']}")
```

Run: [](./main.py)

![](./images/instances-status.png)

Remove `third instance` from `main.tf` and run:

```sh
terraform apply --auto-approve
```

Then run python again: [](./main.py)

![](./images/remove-instance.png)

**Option 2 (extended status)**

```python
import boto3

ec2_client = boto3.client('ec2', region_name="eu-west-3")

statuses = ec2_client.describe_instance_status()
for status in statuses['InstanceStatuses']:
  ins_status = status['InstanceStatus']['Status']
  sys_status = status['SystemStatus']['Status']
  state = status['InstanceState']['Name']
  print(f"Instance {status['InstanceId']} is {state} with instance status is {ins_status} and system status {sys_status}")
```

![](./images/extended-status.png)


### Extend the Python script to continuously check the status of EC2 Instances in a specific interval

Run to install `schedule` module:
```sh
uv sync
```


```python
import boto3
import schedule
import time

ec2_client = boto3.client('ec2', region_name="eu-west-3")

def check_instance_status():
  statuses = ec2_client.describe_instance_status(
    IncludeAllInstances=True
  )
  for status in statuses['InstanceStatuses']:
    ins_status = status['InstanceStatus']['Status']
    sys_status = status['SystemStatus']['Status']
    state = status['InstanceState']['Name']
    print(f"Instance {status['InstanceId']} is {state} with instance status is {ins_status} and system status {sys_status}")
  
  print("###############################\n")


schedule.every(5).seconds.do(check_instance_status)

while True:
  schedule.run_pending()
  time.sleep(1)
```

Destroy instances:

```sh
terraform destroy
```

![](./images/demo.gif)
