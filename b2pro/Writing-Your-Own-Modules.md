## Ansible Modules 
- **ansible-modules-core**   : maintained by Ansible 
- **ansible-modules-extras** : community maintained

## Writing Modules

### Environment Setup
This makes sure when we run ansible its run on downloaded version
> Optional dependencies `pip install pyyaml jinja2`
```bash
mkdir ansible-module; cd ansible-module
git clone git://github.com/ansible/ansible.git --recursive
source ansible/hacking/env-setup
chmod +x ansible/hacking/test-module
```

### Writing a Module using bash
* Create a module `vim file_upper` 
```bash
#!/bin/bash
source $1 #Warning! source user arg is Dangerous.
original=$(cat $file)
content=$(echo $original | tr '[:lower:]' '[:upper:]')
# to make module idempotent
if [[ "$original" == "$content" ]]; then
        CHANGED="false"
else
        CHANGED="true"
        echo $content > $file
fi

cat <<EOF
{ "changed":$CHANGED, "content":"$content"}
EOF
```
* Executible Permission `chmod +x file_upper`
* Test `ansible/hacking/test-module -m file_upper -a file=example_file.txt`

### Writing a Module using Python
* Create a module `vim wp_user`
```py
#!/usr/bin/python
from ansible.module_utils.basic import *

def main():
  module = AnsibleModule(
    argument_spec = dict(
      name = dict(required=True)
    )
  )

  params = module.params
  module.exit_json(changed=True, name=params['name'])

if __name__ == '__main__':
    main()
```
* test with and without arg `ansible/hacking/test-module -m wp_user` & `ansible/hacking/test-module -m file_upper -a name="foo"`