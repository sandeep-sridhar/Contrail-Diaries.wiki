Welcome to the Heat-Orchestration-Template wiki!

# Heat - What is it ?

It is a template that describes the infrastructure for a cloud application. There are three building blocks of Heat module.

* heat-client : A cli utility that communicates with heat-api module to run heat api.
* heat-api: Provides openstack native REST APIs that processes the api requests by sending them to heat-engine through RPCs.
* heat-engine: Responsible for launching the heat templates and giving necessary events back to the consumer.

# Basic heat template 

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

There could be cases where we would want users to input values that are restricted. Let us say a nova instance should have at the least `m1.medium` as a flavor. You don't want to permit users inputing a flavor below `m1.medium`. Higher flavors are fine. This is how you do it. 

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

A more sophisticated template that handles the password requirements is shown below 

```
parameters:
  database_password:
    type: string
    label: Database Password
    description: Password to be used for database
    hidden: true
    constraints:
      - length: { min: 6, max: 8 }
        description: Password length must be between 6 and 8 characters.
      - allowed_pattern: "[a-zA-Z0-9]+"
        description: Password must consist of characters and numbers only.
      - allowed_pattern: "[A-Z]+[a-zA-Z0-9]*"
        description: Password must start with an uppercase character.
```

## Template output can be provided as well 

Let's say, we spun a nova instance. It would be wise if we provide the IP address of the newly created instance to the user. It will avoid accessing the horizon just to know the IP address. 

```
outputs:
  instance_ip:
    description: The IP address of the deployed instance
    value: { get_attr: [my_instance, first_address] }
```

get_attr is an in-built function with which we can extract IP address of an instance post spawning. 