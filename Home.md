#Welcome to the chef-poc wiki!

##What is Chef ?


##Why Chef ?


## Chef Terminology

###  Resource

A resource represents a piece of infrastructure and its desired state, such as a package that should be installed, a service that should be running, or a file that should be generated.

### Recipe

A recipe is a collection of resources that describes a particular configuration or policy. A recipe describes everything that is required to configure part of a system. Recipes do things such as:
- install and configure software components.
- manage files.
- deploy applications.
- execute other recipes.

**When you don't specify a resource's action, Chef applies the default action.**

### CookBook

A cookbook is the fundamental unit of configuration and policy distribution. A cookbook defines a scenario and contains everything that is required to support that scenario:

- Recipes that specify the resources to use and the order in which they are to be applied
- Attribute values
- File distributions
- Templates
- Extensions to Chef, such as libraries, definitions, and custom resources
