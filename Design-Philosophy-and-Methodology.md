# Design Philosophy 
In order to create a DSL design that supports different types of machine identities such as X.509 Certificates, JWT Tokens, et cetera, the first step is taken was to categorize machine identities by use cases. Namely, whether the machine identity is used for authorization or authentication. This helps to further recognize the common attributes of these different identities, which will later be defined as primitive types that can be given to custom machine identity types. The machine identities in the following diagrams are not exhaustive, merely exemplary, which can be further explored and refined during the implementation. 

# Machine Identity types used by Authorization vs Authentication
![Authorization vs Authentication](https://github.com/Practicums/machine_identity_dsl/blob/main/diagrams/Machine%20Identities%20by%20Authorization%20vs%20Authentication.png)

The low-fidelity machine identity attributes that are recognized in the diagram above can be defined as primitive types and be used to construct a custom machine identity type. Since these attributes are explicit in specific use cases, the following diagram merely provides a low-fidelity model.

# Machine Identity Attributes by Use Cases
![Machine Identity Attributes by Use Cases](https://github.com/Practicums/machine_identity_dsl/blob/main/diagrams/Machine%20Identity%20By%20Use%20Cases.png)


# Methodology
We propose a design for the domain-specific language by defining keywords and generating possible use case scenarios. We iterate over the process to refine the language. This document includes a description of the keywords of the language with synonyms that could be used in their stead. We have also included example scenarios that contain subqueries that will make up the end result.
