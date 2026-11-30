# Releasing to Maven Central

The bundles and features are published to Maven Central by hand from a local checkout, under the groupId `com.vogella.eclipse.themes`.
The p2 update site stays the install channel and is built by CI as before.

The release script of the fleet hub ([vogellacompany/fleet-eclipse](https://github.com/vogellacompany/fleet-eclipse), `docs/maven-central.md` there, which also lists the prerequisites) sets the plain versions from the manifests and `feature.xml` files, deploys the parent, bundles and features, and restores the working tree.
Run it in a terminal where `gpg` can ask for the passphrase:

```bash
~/git/fleet-eclipse/bin/central-release.sh --dry-run .
~/git/fleet-eclipse/bin/central-release.sh .
```

Features and bundles without Java publish placeholder sources and javadoc jars, switched on by `central.placeholder.phase` in their `build.properties` or `pom.xml`.
Every module without a `pom.xml` sets `tycho.pomless.parent = ../..`, because its published pom would otherwise name the `plugins` or `features` aggregator as parent, which is not on Central.

`--dry-run` builds and signs the deployment and lists it without uploading.
The real run publishes as soon as Central's validation passes; a published version can never be changed or removed.

Afterwards tag the release.
