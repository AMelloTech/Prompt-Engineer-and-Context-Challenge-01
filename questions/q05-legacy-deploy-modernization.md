---
question: 5
title: "Legacy-Deploy-Modernization"
framework: "B-A-B (Before-After-Bridge)"
provider: "OpenAI"
model: "GPT 6 Luna"
effort: "extra high"
status: "final"
---

## Scenario

During a production review, Doc Brown pulled the Chronos manifest and found a
Deployment George McFly wrote three years ago. Nobody has touched it since,
and much of what the company standard now requires is missing. Modernizing it
landed on our desk (see the general context in
[`context/hill-valley-tech.md`](../context/hill-valley-tech.md)).

## Prompt

```
Before: The Chronos API runs from a three-year-old Kubernetes Deployment. It has a single replica, uses the mutable chronos-api:latest image tag, and embeds DB_PASSWORD and JWT_SECRET as plaintext values in the manifest. The values below are placeholders.

apiVersion: apps/v1
kind: Deployment
metadata:
  name: chronos-api
  namespace: production
spec:
  replicas: 1
  selector:
    matchLabels:
      app: chronos-api
  template:
    metadata:
      labels:
        app: chronos-api
    spec:
      containers:
      - name: api
        image: chronos-api:latest
        ports:
        - containerPort: 8080
        env:
        - name: DB_PASSWORD
          value: "example-db-password"
        - name: JWT_SECRET
          value: "example-jwt-secret"

After: The modernized version needs to have high availability, versioned images, secrets outside the manifest, resource request, limits, liveness, readiness probe, securityContext not root and the other best practices

Bridge: Transform the Before manifest using these rules:

1. Replace the single replica with three replicas. Use a rolling update with maxUnavailable: 0, spread replicas across nodes, and add a PodDisruptionBudget.
2. Replace chronos-api:latest with a fixed version tag. If the actual released version is unknown, use a clearly marked example that must be confirmed before deployment.
3. Replace plaintext DB_PASSWORD and JWT_SECRET values with valueFrom.secretKeyRef references to a separately provisioned Kubernetes Secret. Never embed secret values or fabricate credentials.
4. Add CPU and memory requests and limits. Label suggested values as starting points, not measured requirements.
5. Add liveness and readiness probes and, if useful, a startup probe. Preserve port 8080. Mark unknown health endpoints as assumptions requiring validation.
6. Enforce non-root execution, disable privilege escalation, drop unnecessary Linux capabilities, and use RuntimeDefault seccomp. Mark image compatibility requirements.
7. Preserve the name chronos-api, production namespace, selector and matching pod labels. Return valid multi-document Kubernetes YAML with concise deployment prerequisites. Do not claim that it is production-ready without validation.
```

## Model

**Model used:** GPT 6 Luna (OpenAI), extra high effort, December 28, 2026.

**Why this model:** the task touches many Kubernetes fields at once (HA, probes, security context, secrets); higher reasoning effort was selected to help ensure consistent changes.

## Output

Fresh response to the prompt above, as returned by the model. The YAML and deployment prerequisites are preserved without content edits.

```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: chronos-api
  namespace: production
spec:
  replicas: 3
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 0
      maxSurge: 1
  selector:
    matchLabels:
      app: chronos-api
  template:
    metadata:
      labels:
        app: chronos-api
    spec:
      # Requires at least three eligible nodes to place one replica on each.
      topologySpreadConstraints:
        - maxSkew: 1
          topologyKey: kubernetes.io/hostname
          whenUnsatisfiable: DoNotSchedule
          labelSelector:
            matchLabels:
              app: chronos-api
      securityContext:
        runAsNonRoot: true
        seccompProfile:
          type: RuntimeDefault
      containers:
        - name: api
          # Example version only. Confirm the released tag before deployment.
          image: chronos-api:1.0.0-example
          imagePullPolicy: IfNotPresent
          ports:
            - name: http
              containerPort: 8080
              protocol: TCP
          env:
            - name: DB_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: chronos-api-secrets
                  key: DB_PASSWORD
            - name: JWT_SECRET
              valueFrom:
                secretKeyRef:
                  name: chronos-api-secrets
                  key: JWT_SECRET
          # Starting points only; tune using observed workload behavior.
          resources:
            requests:
              cpu: 100m
              memory: 128Mi
            limits:
              cpu: 500m
              memory: 512Mi
          livenessProbe:
            # Assumed endpoint; validate against the application.
            httpGet:
              path: /health/live
              port: http
            initialDelaySeconds: 10
            periodSeconds: 10
            timeoutSeconds: 2
            failureThreshold: 3
          readinessProbe:
            # Assumed endpoint; validate against the application.
            httpGet:
              path: /health/ready
              port: http
            periodSeconds: 5
            timeoutSeconds: 2
            failureThreshold: 3
          securityContext:
            allowPrivilegeEscalation: false
            readOnlyRootFilesystem: true
            capabilities:
              drop:
                - ALL
---
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: chronos-api
  namespace: production
spec:
  minAvailable: 2
  selector:
    matchLabels:
      app: chronos-api

```

Before deployment, provision the `chronos-api-secrets` Secret in `production` with `DB_PASSWORD` and `JWT_SECRET` keys through your approved secret-management process; this manifest contains no credential values. Confirm the image tag, health endpoints, and that the image runs as non-root and supports a read-only root filesystem (or add appropriate writable mounts). The resource values are initial suggestions, not measured requirements. Ensure the cluster has at least three eligible nodes and validate rollout and disruption behavior in your environment; this manifest is not production-ready without those checks.

## Rationale

**Before** supplies the legacy Deployment, including its single replica, mutable image tag and placeholder plaintext credentials.

**After** describes the desired high availability, versioned images, external secrets, resource requests and limits, probes, and non-root execution.

**Bridge** now specifies the transformation of each problem: one replica to three with a rolling update, hostname topology spread and a disruption budget; mutable image tag to a clearly marked fixed example; plaintext credentials to `secretKeyRef`; explicit starting resource values; liveness and readiness probes on port 8080; and a non-root, restricted security context. It also requires preserving the original identity and labeling any unknowns instead of inventing environment details.

**Review and validation:** The model returned a Deployment and PodDisruptionBudget with the requested transformations and called out the actual image tag, health endpoints, secret provisioning, node eligibility and image compatibility as prerequisites. Both YAML documents parsed successfully. No manifest was applied to a cluster; scheduling behavior, health probes and workload compatibility remain unverified. The response deliberately does not claim production readiness.
