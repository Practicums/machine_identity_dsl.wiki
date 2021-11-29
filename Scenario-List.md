# Certificate Lifecycle Scenarios
## Issuance

1. **Scenario**: List all certificates issued by CA X.
   * Given a CA called X.
   * If a certificate is issued by X.
   * Then list it down

   **Keywords**: 
   * **Verbs**:
      List <br />
   * **Noun**:
      Certificates,
      CA

2. **Scenario**: List all approved (trusted) CAs. 
   * Given the list of CAs
   * If a CA is approved
   * Then list it down

   **Keywords**: 
   * **Verb**:
   List <br />
   * **Noun**:
   CA, 
   * **adjective**:
   approved/trusted: CA is a certificate authority; it issues certificates to clients.

3. **Scenario**: List all TLS certificates in clusters A, B, and C with a private issuer.
   * Given cluster A, cluster B, and cluster C
   * Given a private issuer
   * Get all TLS certificates 

   **Keywords**: 
   * **Verb**:
      List <br />
   * **Noun**:
      TLS Certificate, 
      Cluster, 
      Private CA

## Expiration


1. **Scenario**: List certificates that are due to expire
   * Given the date is MM/DD/YY
   * If the machine identities expire in X days
   * Then list the certificates

   **Keywords**: 
   * **Verb**: Expire, List <br/>
   * **Noun**: Certificate, Machine Identity

2. **Scenario**: Expire certificates that have invalid CA X
   * Given the CA of a certificate is X
   * If phase of the certificate is not Expired
   * Update the lifecycle phase to Expired

   **Keywords**: 
   * **Verb**: List <br/>
   * **Noun**: Certificate, CA, lifecycle

## Renewal

1. **Scenario**: Renew certificates for a service entity 
   * Given the service entity
   * Given the new certificate
   * Then renew the service entity with new certificate

   **Keywords**:
   * **Verb**: Renew <br />
   * **Noun**: Service Entity, Certificates

2. **Scenario**: List all certificates that have recently been renewed
   * Given the service entity
   * A list of certificates that have been renewed within a specific time period

   **Keywords**: 
   * **Verb**: Renew <br />
   * **Noun**: Service Entity, Certificates

3. **Scenario**: Renew TLS certificates on all pods that are part of microservice M
   * Given the microservice M
   * Get all pods for microservice M
   * Check for certificates of each pod P from list that need renewal
   * Renew the TLS certificate of pod P

   **Keywords**: 
   * **Verb**:
	Renew,
	Check,
	Get <br />
   * **Noun**:
	Microservice,
	Pod, TLS Certificate


## Installation

1. **Scenario**: Provision TLS certificates to all pods and services in namespace N
   * Given a namespace N
   * For each service S in N
   * For each pod P in S
   * Provide a TLS certificate to P
   * Provide a TLS certificate to S

   **Keywords**: 
   * **Verb**:
Provide,
Provision <br />
   * **Noun**:
Namespace,
Pod,
Service,
TLS certificate
	
2. **Scenario**: Install a new certificate for newly created service entity
   * Given the newly created workload identity is X
   * Install certificate for X workload

   **Keywords**: 
   * **Verb**:
	Install <br />
   * **Noun**: 
	Service Entity

3. **Scenario**: List all identities of a specific domain where the certificates have finished the installation phase of the lifecycle.
   * Given the trust domain is X
   * If current phase of the identity is after installation
   * Then list it down

   **Keywords**:
   * **Verb**:
		List,
		Finish <br />
   * **Noun**:
		Certificate,
		Domain,
		Identity,
		Phase,
		Lifecycle

## Replacement

1. **Scenario**: Resolve self-signed certificates for a service entity
   * If certificate is self-signed
   * Remove the certificate for the service entity
   * Install legitimate certificates

   **Keywords**: 
   * **Verb**:
      Resolve, 
      Remove,
      Install <br />
   * **Noun**:
      Service entity

2. **Scenario**: Resolve certificates issued by CA X from service entities
   * Given the CA X
   * Remove certificates issued by CA X
   * Install other legitimate certificates issued by CA that’s not X

   **Keywords**: 
   * **Verb**: 
      Resolve,
      Remove,
      Install <br />
   * **Noun**:
      Service entity,
      CA

3. **Scenario**: Resolve (Non-conforming) certificates for a service entity
   * Given the service entity
   * Any certificate
   * Remove the certificate for the service entity (or domain)
   * Install conforming certificates 

   **Keywords**:
   * **Verb**:
      Resolve,
Remove,
Install <br />
   * **Noun**:
      Service entity

4. **Scenario**: Replace all TLS certificates with Issuer A in cluster C with TLS certificates with Issuer B
   * Given the Cluster C
   * Given the Issuer A
   * Given the Issuer B
   * Remove TLS certificates with Issuer A in Cluster C
   * Install TLS certificates with Issuer B in Cluster C

   **Keywords** 
   * **Verb**:
      Replace, 
      Remove, 
      Install <br />
   * **Noun**:
      Issuer, 
Cluster,
      Certificates 

## Phase

1. **Scenario**: List the current phase of lifecycle that a service entity is in
   * Given the service entity is X
   * List current phase of lifecycle

   **Keywords**: 
   * **Verb**:
		List <br />
   * **Noun**:
		Certificate,
		Service entity,
		Phase,
		Lifecycle

## Ownership

1. **Scenario**: List certificates owned by a specific domain
   * Given the trust domain is X
   * Then list every certificate in the X trust domain
   
   **Keywords**: 
   * **Verb**:
		Owned,
		List <br />
   * **Noun**:
		Certificates,		
Domain

2. **Scenario**: List certificates issued by a specific CA
   * Given the specific CA is X 
   * List all certificates issued by this CA 
   
   **Keywords**: 
   * **Verb**:
		Issued,
		List <br />
   * **Noun**:
		Certificates,		
CA 


3. **Scenario**: What is my identity/ am I? 
   * Given the pronoun 
   * Provide the current machine’s identity 

   **Keywords**: 
   * **Verb**:
		Be/is/was/am/are…... <br />
   * **Noun**:
		Identity <br />		


# Certificate Authorization Scenarios

1. **Scenarios**: Allow A to access B
   * Given the service entity A and B
   * Allow traffic from A to B

   **Keywords**: 
   * **Verb**: 
	Allow,
		Access <br />
   * **Noun**: 
		Service Entity

2. **Scenarios**: Deny A to access B
   * Given the service entity A and B
   * Deny traffic from A to B

   **Keywords**: 
   * **Verb**:
		Deny,
		Access <br />
   * **Noun**:
		Service Entity 
