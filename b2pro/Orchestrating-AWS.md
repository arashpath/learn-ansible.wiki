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

