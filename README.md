1. Keep 1.12.2 for both avro and avro-tools.
2. a) Add -Dorg.apache.avro.SERIALIZABLE_PACKAGES with the generated Avro package you named, in JAVA_OPTS in manifests/manifest.yml and in the Gradle test task. Only that package, not *.
3. Regenerate the 15 generated files with avro-tools 1.12.2, and show me the diff of the generated code in the plan.
4. Yes, moving avro-tools moves them; no separate items.