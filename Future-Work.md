# Identity Types

## Introduction

In this project, we researched a couple of the most common machine identities in use and categorized them into two types. Namely, token/key based machine identities and account/role based identities. We compiled these common attributes into a list that can be specified for custom machine identity types as well as industry standard identity types.
Below are the diagrams explaining our categorization, machine identity attributes and design for an expandable, user definable machine identity object.

![Authorization vs Authentication](https://github.com/Practicums/machine_identity_dsl/blob/main/diagrams/Machine%20Identities%20by%20Authorization%20vs%20Authentication.png)

Description: The diagram above is a hierarchical structure of machine identity types and their attributes.  It breaks down different machine identity types into more granular entities as you go down the structure of the diagram.  Knowing the different attributes associated with each machine identity is useful in understanding the functionality that a DSL would need to have in order to cover the lifecycle management of that machine identity.





In the following section, we will further discuss the identity types, structures, attributes and typical use cases that can be incorporated into the DSL. 


## 1. JWT Tokens

1. Machine Identity: 
* Header: 
Contains some information regarding the token itself, the algorithm used etc.
* Payload: 
The main ‘data’ being shared using the token.
* Signature: 
An encrypted signature signing the header + payload with the secret.
If the signature does not verify the header and payload, the token is considered invalid.
2. Use Cases:
* Stateless authentication.
* Cross origin resource sharing (CORS)
3. Lifecycle Management
* Depends on the backend implementation.
* Since these tokens are stateless and not stored on the server, lifecycle management varies on each implementation.
4. Scenarios: 
> Verify the signature of token X with secret S.
> * Given a JWT X
> * Get the header, payload and  signature of X.
> * Sign the header and payload with secret S and compare with the signature of X.
> * If the signatures match, then the signature is verified.
> * Else, the signature is invalid.

> Keywords - Verbs:
Verify, 
Sign, 
Get, 
Compare <br/>
Keywords - Nouns:
Token, 
JWT, 
Header,
Payload, 
Signature, 
Secret, 
Verified signature, 
Invalid signature

5. In Comparison with Certificate Scenarios and Other Thoughts
* JWTs can be used for many things and aren’t limited to authentication like other types that we might discuss.


## 2. SSH

1. Machine Identities (public-private key pairs)
* Host Keys
* Guarantee authenticity of server and create encrypted tunnel
* Authorized Keys
* Authorize session access
2. Use Cases
* Securing privileged access
* Automating routine processes
* Controlling Cloud Access
* Securing DevOps (quick access to cloud containers)
3. SSH Lifecycle Management
* Discovery
* Map Trust Relationships
* Identify and Remove Orphaned and Duplicate Keys
* SSH Management Policies
* Assign Key Ownership
* Control SSH Identities
* Control SSH configuration files
* Monitoring
4. Scenarios:
> List SSH keys owned by user X
> * Given a user identity of X
> * Return SSH keys created by that user

> Keywords - Verb:
List, 
Own<br/>
> Keywords - Noun:
User

5. In Comparison with Certificate Scenarios and Other Thoughts
* Generally, SSH scenarios are similar to certificate scenarios.  One key difference is the fact that SSH keys are not bound to a specific owner in a formal way like a certificate binds an identity or key to an owner.  Another main difference is that SSH keys don’t expire so correct rotation functionality that includes information about when an SSH key was created and how long it should be valid for is important in a DSL implementation.


## 3. SSH Certificates

* SSH certificate scenarios are very closely linked to the certificate scenarios mentioned in the Scenario List section.  SSH certificates are variants of X.509 certificates where SSH keys are attached to a signed certificate.

## 4. Defining Machines On Cloud

1. Machine Identities
* Machine type (required) - VM, EBS Volume/Snapshot, Instance, Compute Engine
* Platform type (required) - AWS, GCP, Microsoft Azure
* Instance ID (required) - could be AMI ID, instance ID, EBS volume ID, or EBS snapshot ID
* Project ID 
* Zone - Availability zone of the machine
* Name
2. Use Cases:
* Creation of instances
* Autoscaling of instances
3. Lifecycle Management
* Creation
* Running
* Pause
* Update Specifications
* Terminated
4. Scenarios
> List details on running instances
> * Given a platform
> * Get all running instances/VM with the predefined credentials
> * List all details of the instances

> List the status of an instance with ID X
> * Given a platform A and Instance ID X 
> * List the status of the machine

> List the instances related to an autoscaling group
> * Given the platform X and autoscaling group Y
> * Get the instances associated with the autoscaling group
> * List all instance IDs


## 5. Workload Identities: Role-Based Identity management

1. Machine Identity: 
* IAM roles, Service Account based. Usually consist of Public ID and private key for Service Account/IAM roles.
* Service Accounts/IAM roles define service authorization. 
* Workload Identity follows the following pattern:
* Namespace @ Project ID.iam.serviceaccount.com

2. Use Cases:
* Limit specific workload access to services
* Control specific workload’s authorization to call certain API via account/role restriction.
* Provides least privilege for different pods by assigning roles from individual service accounts. 

3. Lifecycle Management
* Account CRUD (Create, Read, Update, Delete) 
* Role CRUD (Create, Read, Update, Delete) 
* Service CRUD (Create, Read, Update, Delete)
* Depends on backend default or managed by backend servers.

4. Scenarios
> Give XXX account to access XXX service.
> * Given the account is XXX
> * Find the matching XXX service from the service reservoir
> * Add XXX service to account for access.
> Keyword - Verb: Add, Give
> Keyword - Noun: Service, Account

Variants:
> Give XXX role under XXX account to use/access XXX service.<br/>
> Revoke/Remove XXX services from XXX role/accounts.

5. In Comparison with Certificate Scenarios and Other Thoughts:
* Account/Role based instead of Key/Token based. Constraints similar to certificates (e.g. lifespan) can be added. 


## 6. TPM Hardware as the machine identity

1. Machine Identities
* Endorsement Key, which is acting as the secure root of trust. It stays with the TPM and can be used to check the overall integrity of the module. 
* Storage Root key, which is the key that can be set when the ownership is changed.  
* Both EK and SRK hold a public and private key pair. The public key will be handed over to the device provisioning server during the registration process.
* Both private keys will be used to complete the authentication.  
2. Use Cases
* Device Identity authentication and authorization
* Firmware updates control 
* Restrict access by applying full disk encryption  
* Private Key Management
* Grant Secure communication
3. Lifecycle Management
* Changing the ownership of the TPM by changing the SRK
* Changing the EK will lead to an entire change of the TPM
* Manage the credentials (private keys, password) stored in the TPM
4. Scenarios
> Access the service entity with TPM(EK, SRK)
> * Given the service entity
> * Given the EK
> * Given the SRK
> * Access the service entity
> Keyword - Verb: Given, Access
> Keyword - Noun: Service entity, EK, SRK, TPM

5. In Comparison with Certificate Scenarios and Other Thoughts
* If we are using the TPM to store and manage the credentials such as private keys and password, it’s then essentially the same as the Certificate Management. If we are attesting the device identity based on the TPM itself, we are using EK and SRK to help us achieve our goal. 


# Implementation Recommendation

There are important things to keep in mind when carrying out the implementation of a standardized DSL for machine identities.  Perhaps the most important consideration is the usability aspect.  One of the biggest value propositions of such a DSL would be the ability to convey specific actions regarding machine identities in a human readable way that is easy to formulate from the perspective of the user.  There are already many platforms and command line interfaces that allow administrators to manage machine identities so one key differentiation of a developed DSL would be making the administration of these machine identities easier to do.  One example of such syntax which would make this possible is the Cucumber framework for GoLang which is often used for automation testing (https://github.com/cucumber/godog).

Another important consideration and value proposition is the level of extensibility that the DSL should allow for.  There are many different types of machine identities, each with their own unique use cases and attributes.  As a result the DSL should be built in a way that enables not only the original developers to continue to easily expand the functionality for various environments and machine identity types but also for individual contributors.   They should also have a straightforward way of building functionality that would suit their needs as well.  


## Recommended Research Areas

# References 

1. [Device provisioning: Identity attestation with TPM](https://azure.microsoft.com/en-us/blog/device-provisioning-identity-attestation-with-tpm/)
2. [Introducing Workload Identity: Better authentication for your GKE applications](https://cloud.google.com/blog/products/containers-kubernetes/introducing-workload-identity-better-authentication-for-your-gke-applications)
3. [SSH Machine Identity Management] (https://www.venafi.com/resource/SSH-for-dummies)
