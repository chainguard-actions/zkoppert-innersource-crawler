<!-- markdownlint-disable -->

# Hardening Report: zkoppert--innersource-crawler/v1.0.2

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **zkoppert--innersource-crawler/v1.0.2** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

action.yml is a Docker action whose runs.image uses a mutable tag rather than a SHA digest: `image: 'docker://ghcr.io/zkoppert/innersource-crawler:v1'`. Pin it to a digest instead, e.g. ghcr.io/zkoppert/innersource-crawler@sha256:<digest> # v1.

Locations:

- `action.yml:7`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index 1c8d300..a9e8acc 100644
--- a/action.yml
+++ b/action.yml
@@ -4,7 +4,7 @@ author: 'zkoppert'
 description: 'A GitHub Action to create a list of InnerSource repos within an organization.'
 runs:
   using: 'docker'
-  image: 'docker://ghcr.io/zkoppert/innersource-crawler:v1'
+  image: 'docker://ghcr.io/zkoppert/innersource-crawler:v1@sha256:b376b2592d4eac2e107cbebb6070776e98f6eb609d5c5cf20bf1547f99df41ac'
 branding:
   icon: 'check-square'
   color: 'white'

```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses, prior-fix

**Notes:**

Pinned runs.image to docker://ghcr.io/zkoppert/innersource-crawler:v1@sha256:b376b2592d4eac2e107cbebb6070776e98f6eb609d5c5cf20bf1547f99df41ac (digest resolved via registry lookup, matches previous harden); docker:// scheme and tag kept inline.

