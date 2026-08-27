# platform-demo-app

A throwaway app that demonstrates the three-tier `platform-automation` pattern.

```
.github/workflows/ci.yml   ← this repo: ~10 lines, just `uses:` the wrapper
        ↓ calls
leventeren-deop/platform-automation/.github/workflows/wcs-java-ci.yml@v1   ← wrapper (bakes JDK/target)
        ↓ calls
leventeren-deop/platform-automation/.github/workflows/reusable-ant.yml@v1  ← generic core (the real steps)
```

Push to `main` → the wrapper runs `ant war` → uploads `deploys/demo.war` as the
`drop` artifact. Watch it in the **Actions** tab.
