## Orchestrating AWS

### Prerequisites
  - Create an AWS account and IAM User
    > User `AnsibleBook` in Group `AnsibleGroup` with permissions of
    `AmazonEC2FullAccess` & `AmazonVPCFullAccess`
  - Choose Region US West (Oregon) `us-west-2`
  - Create Key pair `aws-ansible` and Security Group `ssh-and-http` with inbound rules to allow port 80 from Anywhere and 22 from My IP
  - Install required plugin `pip install boto`
  - Set AWS Credentials in `~/.aws/credentials`
    ```ini
    [default]
    aws_access_key_id = AWS00ACCESS00KEY00ID
    aws_secret_access_key = aws+secret+access+key+for+ansiblebookusr
    ```

### Create, View and Deleting Instance
  - `ansible-playbook -i 'localhost,' <action>_playbook.yml`

### WordPress instance in AWS
  - Create an EC2 instance in AWS
    ```bash
    ansible-playbook -i 'localhost' manage-instance.yml
    ```
  - Check AWS console and add instance public dns in inventory
  - Run `install-wordpress.yml` playbook
    ```
    ansible-playbook -i inventory install-wordpress.yml
    ``` 

### Dynamic Inventories
  > Download [ec2.py](https://raw.github.com/ansible/ansible/devel/contrib/inventory/ec2.py)
  and [ec2.ini](https://raw.githubusercontent.com/ansible/ansible/devel/contrib/inventory/ec2.ini).

  ```bash
  ansible_repo="https://raw.githubusercontent.com/ansible/ansible/devel/contrib"
  curl -O $ansible_repo/inventory/ec2.py
  curl -O $ansible_repo/inventory/ec2.ini
  sed -i -e '/rds = False/s/^#//' -e '/elasticache = False/s/^#//' ec2.ini
  ```

