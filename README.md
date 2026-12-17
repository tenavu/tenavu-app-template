# tenavu-app-template

Template of a Mule 4 application for CloudHub, on the [tenavu-app-parent](https://tenavu.com/tools/bom/): the versions of the connectors, the plugins and MUnit come from the parent, so no dependency has a version.

It is a small API. It builds and tests on Mule Community Edition, with public repositories only.

## What is in it

| Path | What it is |
|---|---|
| `pom.xml` | Inherits `tenavu-app-parent` from Maven Central. Dependencies with no version. |
| `src/main/resources/api/my-app-api.raml` | The spec: `GET /health` and `GET /greetings/{name}`. |
| `src/main/mule/my-app-api.xml` | The APIkit router and one flow for each operation of the spec. |
| `src/main/mule/global.xml` | The configuration: properties by environment, the tenavu logger and errors, the listener. |
| `src/main/mule/error-handler.xml` | The global error handler: tenavu-errors answers each failure from `tenavu/errors.yaml`. |
| `src/main/resources/properties/` | `config.yaml` for every environment, `config-<mule.env>.yaml` for each one. |
| `src/main/resources/cicd/deployment.yaml` | The deployment of each environment (replicas, size, runtime, channel). Read by the pipeline. |
| `src/test/munit/` | Three MUnit tests that call the application through its listener. |

## Use it

1. Press **Use this template** on GitHub, or copy the files.
2. In `pom.xml`, change `groupId`, `artifactId`, `name` and `description`. Rename the files and flows that say `my-app`, in the spec, in `src/main/mule/` and in the tests.
3. Replace the two operations of the spec with your own. APIkit matches a flow to an operation by the flow's name: `get:\health:my-app-config`.
4. Add the connectors you use as dependencies with no version, as in [the page of the parent](https://tenavu.com/tools/bom/) (the versions it manages are listed there).

## Build and test

Java 17 and Maven 3.9.

```bash
mvn clean verify
```

On Mule Community Edition, MUnit starts the application on a free port and runs the tests. The application's own settings are in `config-local.yaml`; on CloudHub, set the property `mule.env` (`dev`, for example) to read `config-dev.yaml`.

## Deploy

The template has no deployment of its own: the pipeline deploys the version you built, and `cicd/deployment.yaml` says how, for each environment. Change it without a new version of the application. The deployment of the tenavu projects is the Anypoint CLI on CloudHub 2.0.

The Mule runtime of a deployment is the pipeline's to choose, not the pom's. The file lists a runtime for each environment. Keep it on the same 4.9 line as `app.runtime` of the parent, which is the runtime MUnit starts.

## Mule Enterprise

The defaults are for Community Edition. A company with Mule Enterprise sets `mule.product` and `mule.coverage` in its own parent, which inherits `tenavu-app-parent`, and keeps its repository credential in `settings.xml`. The page of the parent shows how.

## Tested

The build and the three tests pass on Mule Community Edition. Not tested: a Mule Enterprise runtime, and opening the project in Anypoint Studio or Anypoint Code Builder.

## Licence

Apache-2.0.
