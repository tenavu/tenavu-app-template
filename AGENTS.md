# tenavu-app-template

Template of a Mule 4 application on `tenavu-app-parent`. Public. Written in English.

Stack: Mule 4.9, Java 17, Maven 3.9, APIkit, MUnit.

## Rules

- Build and test on Mule Community Edition with public repositories only: `mvn -s ~/.m2/clients/mule-opensource.xml clean verify` (Java 17).
- The pom keeps no version on a dependency the parent manages. The parent's version is the only one written, and it follows the latest release of `tenavu-app-parent`.
- Nothing here names an organisation, an Exchange asset, a private repository or a host. It must work for any company.
- A change to `cicd/deployment.yaml` keeps only the keys the Anypoint CLI deploy supports (no public URL).
- After a change: `mvn clean verify` passes, and the README's table and steps still match the files.
