Welcome to the Heat-Orchestration-Template wiki!

## Basic heat template 

This template below can be used to deploy a single compute instance. 

    heat_template_version: 2015-04-30

    description: Simple template to deploy a single compute instance

    resources:
      my_instance:
        type: OS::Nova::Server
        properties:
          key_name: my_key
          image: F18-x86_64-cfntools
          flavor: m1.small

This is hard-coding which is not a preferred way in today's world. 

## Dynamically passing values in HOT 

We need to be able to pass the key-value pairs dynamically ( values rather ). So, here is how you do it. 

```
heat_template_version: 2015-04-30

description: Simple template to deploy a single compute instance

 parameters:
  key_name:
    type: string
    label: Key Name
    description: Name of key-pair to be used for compute instance
  image_id:
    type: string
    label: Image ID
    description: Image to be used for compute instance
  instance_type:
    type: string
    label: Instance Type
    description: Type of instance (flavor) to be used

resources:
  my_instance:
    type: OS::Nova::Server
    properties:
      key_name: { get_param: key_name }
      image: { get_param: image_id }
      flavor: { get_param: instance_type }
```

## Defining default values for input parameters

As coded below, if there is no value specified for `instance_type`, the default `m1.small` is assumed.

```
parameters:
  instance_type:
    type: string
    label: Instance Type
    description: Type of instance (flavor) to be used
    default: m1.small
```

## Hiding the input 

There could be cases where we would not want to show the user's input on screen. Classic example is password. 

```
parameters:
  database_password:
    type: string
    label: Database Password
    description: Password to be used for database
    hidden: true
```

## Restricting user input

There could be cases where we would want users to input values that are restricted. Let us say a nova instance should have at the least `m1.medium` as the flavor. You don't want to permit users inputing a flavor below `m1.medium`. Higher flavors are fine. This is how you do it. 

```
parameters:
  instance_type:
    type: string
    label: Instance Type
    description: Type of instance (flavor) to be used
    constraints:
      - allowed_values: [ m1.medium, m1.large, m1.xlarge ]
        description: Value must be one of m1.medium, m1.large or m1.xlarge.
```