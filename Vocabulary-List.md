# Glossary Lists

## Nouns

| Name                       | Value                                                                                                                            | Synonyms             |
| -------------------------- | -------------------------------------------------------------------------------------------------------------------------------- | -------------------- |
| Machine Identity Type      | TLS, SSH, Code signing                                                                                                           |                      |
| Certificate                | Indicating digital certificates such as X.509.                                                                                   | Digital certificate, |
| Domain                     | An individual, organization, environment or department running their own independent machine identity lifecycle infrastructure   | Environment          |
| Service Entity             | Indicating services provider such as virtual machines, microservices, processes, domain, etc., that may own or use a certificate | Service Endpoint,    |
| Workload                   |
| Certificate Authority (CA) | CAs are entities that are tasked with issuing certificates to clients.                                                           | CA,                  |
| Phase                      | Possible phase of a lifecycle in order (Invalid, Failed, Request, Issuance, Installation, Renewals, Replacements, Expiration)    | Stage                |
| Lifecycle                  | If the identity has passed a phase in a lifecycle, it has finished that phase and the ones before as well.                       |                      |
| Pod                        | The most basic deploying Kubernetes unit.                                                                                        | unit                 |
| Service                    | A logical abstraction referring to a group of pods working together to provide a service in Kubernetes.                          | job                  |
| Namespace                  | A namespace provides an environment to isolate groups of resources within a  single Kubernetes cluster                           | environment          |
| TLS Certificate            | A TLS certificate is a digital certificate that is used to provide security to the                                               |                      |

## Verbs

| Name      | Value                                                                                                                                               | Synonyms                                                          |
| --------- | --------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------- |
| Resolve   | Remove non- conforming certificates and Install conforming certificates - (System needs to more sophisticated and better defined to implement this) | Fix                                                               |
| Install   | Set up conforming certificates for corresponding entities.                                                                                          | Setup, Create                                                     |
| Remove    | Detach the list of non-conforming certificates owned by an entity/domain                                                                            | Delete, Get rid of, Withdraw, Discard, Abolish, Remediate, Revoke |
| Renew     | Updating the certificates.                                                                                                                          | Update, Refresh                                                   |
| Finish    | In lifecycle, if identity is in any phase after the installation phase, then it said to have finished the installation phase                        | Complete,                                                         |
| Verify    | Check if the corresponding entity has valid attributes                                                                                              | Check                                                             |
| Get       | Fetch the corresponding details                                                                                                                     | Fetch, List, What are, Who are, Can I have                        |
| List      | Output the corresponding information in the form of a list.                                                                                         | Showcase                                                          |
| Expire    | Going past the expiration date; becoming outdated.                                                                                                  | invalidate                                                        |
| Approve   | Grant the access or operation                                                                                                                       | accept                                                            |
| Deny      | Reject the access or operation                                                                                                                      | Reject                                                            |
| Access    | The ability to conduct operations on targeted entity e.g. read                                                                                      |                                                                   |
| Provision | Apply and install                                                                                                                                   | Provide                                                           |

## Adjectives/Constraints

| Name           | Value                                                                                                                                         | Synonyms |
| -------------- | --------------------------------------------------------------------------------------------------------------------------------------------- | -------- |
| Non-conforming | Refers to invalid certificates such as expired certificates, certificates from not recognized issuers, CAs, etc. or if the CA is compromised. | Invalid  |
| Approved       | Agreed upon and set as satisfactory                                                                                                           | Valid    |