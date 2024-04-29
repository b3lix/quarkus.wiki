**Quarkus Health Check for JWKS Keys #36352**

**Issue Description & Requirements**

* When building native Quarkus applications using the smallrye-jwt extension, keys are normally retrieved at build time or at least their location is provided. If there's a typo in a local location, the build fails immediately. 
* **Enhancement Request:** Make this behavior consistent for remote HTTP(s) locations. Currently, failures in accessing remote keys only occur at runtime. 
* **Goal:** Address this without breaking backwards compatibility.


![firefox_bUncWxXRXr](https://github.com/b3lix/quarkus/assets/44947981/545420a3-ca3b-43c6-beaa-654e6649a268)

**Design of the Fix**

* **Decision:** Problem will be fixed in the smallrye-jwt library ([https://github.com/smallrye/smallrye-jwt/issues/478](https://github.com/smallrye/smallrye-jwt/issues/478)) for greater benefit to downstream projects.
* **Approach:**
    * Introduced a new configuration attribute (avoids breaking changes).
    * Added code to fetch public and private keys using `getResourceStream`. Keys are stored for later use during signing.

**Changes**
First a new configuration attribute was introduced to avoid disrupting existing behavior. Then for both private and public keys code was added to fetch them Via existing getResourceStream utilities and store them in already defined variables, these are later used in JwtSignatureImpl.class for signing.

![firefox_9U2MO6VYbk](https://github.com/b3lix/quarkus/assets/44947981/b1482b7d-08ad-4cf2-a3e4-d40596d32c08)


* **Challenges:**
    * Complexity of relationships between several repositories.
    * Build time due to the size of these repositories.
    * Difficulty in direct testing (bug specific to native builds + remote JWKS). Needed to create a workaround for simulated releases.

## UML Use Cases

### before the PR

![before](https://github.com/b3lix/quarkus/assets/45271116/6f7eae0d-db76-4427-9f14-f8b7245135d9)

### after the PR

![after](https://github.com/b3lix/quarkus/assets/45271116/e7063cb9-e38a-4171-906d-8c766a7b5a09)



**Submit the Fix**

* **Pull Request:**  Created on the smallrye GitHub project ([https://github.com/smallrye/smallrye-jwt/pull/787](https://github.com/smallrye/smallrye-jwt/pull/787)).
* **Expected Outcome:** Fix will likely be included in upcoming smallrye and Quarkus releases.