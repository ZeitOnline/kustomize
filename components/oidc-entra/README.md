# 'oidc-entra' component

Sets up oauth-proxy for use with MS Entra.
I'm not sure how reusable this is, it's mostly here because this is a public repo,
so we can share the setup between vivi and zeit.web.

## Usage

Include the component as a separate kustomize layer/folder;
this is required by kustomize mechanics to make config map overrides work:

```yaml
# k8s/base/oauth/kustomization.yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

components:
  - github.com/ZeitOnline/kustomize/components/oidc-entra?ref=XXX
```

Use the base layer per environment, and configure these required settings:

```yaml
# k8s/staging/kustomization.yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

resources:
  - ../base/oauth

images:
  - name: oauth
    newName: quay.io/oauth2-proxy/oauth2-proxy
    newTag: "vXXX"

configMapGenerator:
  - name: oauth
    behavior: merge
    literals:
      - OAUTH2_PROXY_COOKIE_NAME=XXX
      # optional
      # - OAUTH2_PROXY_ALLOWED_GROUPS=abcdef

patches:
  - target:
      kind: ExternalSecret
      name: oauth
    # The secret must contain at leat these keys:
    # client_id, client_secret, redirect_url, oauth_proxy_cookie_secret
    patch: |-
      - op: replace
        path: /spec/data/0/remoteRef/key
        value: zon/v1/azure/activedirectory/oidc/XXX/XXX

  - target:
      kind: HTTPRoute
      name: oauth
    patch: |-
      - op: replace
        path: /spec/hostnames/0
        value: XXX.staging.zeit.de
      - op: replace
        path: /spec/parentRefs/0/name
        value: envoy-internal
```

Enable authentication by attaching a `SecurityPolicy` like this to an `HTTPRoute`:

```yaml
apiVersion: gateway.envoyproxy.io/v1alpha1
kind: SecurityPolicy
metadata:
  name: oauth
spec:
  targetRefs:
    - group: gateway.networking.k8s.io
      kind: HTTPRoute
      name: XXX
  extAuth:
    http:
      backendRefs:
        - name: oauth
          port: 4180
    headersToExtAuth:
      # - Authorization (used by nightwatch) is always included by Envoy
      - Cookie
```
