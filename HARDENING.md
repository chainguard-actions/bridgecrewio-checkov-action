<!-- markdownlint-disable -->

# Hardening Report: bridgecrewio--checkov-action/v12.1347.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **bridgecrewio--checkov-action/v12.1347.0** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

Docker action runs.image uses a mutable tag instead of a SHA digest: `image: 'docker://bridgecrew/checkov:2.0.930'`. Pin to `bridgecrew/checkov@sha256:<digest> # 2.0.930`.

Locations:

- `action.yml:69`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index c8842d1..4398380 100644
--- a/action.yml
+++ b/action.yml
@@ -67,7 +67,7 @@ branding:
   color: 'purple'
 runs:
   using: 'docker'
-  image: 'docker://bridgecrew/checkov:2.0.930'
+  image: 'docker://bridgecrew/checkov:2.0.930@sha256:079148f3df7777a62f196f1ffdbaeca5b41a72a3a66412df1d4a5cecc6aaf08a'
   args:
     - ${{ inputs.directory }}
     - ${{ inputs.check }}

```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses, prior-fix

**Notes:**

Pinned runs.image to docker://bridgecrew/checkov:2.0.930@sha256:079148f3df7777a62f196f1ffdbaeca5b41a72a3a66412df1d4a5cecc6aaf08a, keeping the docker:// scheme and the tag. The digest came from a registry lookup and is the same as the one in the previous harden. Docker args were left unchanged.

