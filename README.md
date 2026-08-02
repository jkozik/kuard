# kuard — hello-world sanity check

**Cluster:** knode208-v136 (v1.36.1)  
**Namespace:** default  
**Deployed:** June 2026  
**Manifest:** `kuard-svc-dep.yml`

---

## Purpose

Minimal live deployment used to verify the cluster is healthy: networking, scheduling, DNS,
and NodePort reachability all work. Also serves as the first target for Envoy Gateway HTTPRoute
setup (Phase 3).

---

## Image note

The original kuard image (`gcr.io/kuar-demo/kuard-amd64:1`) from the *Kubernetes Up and Running*
book is no longer publicly accessible — gcr.io was shut down and the replacement on Google
Artifact Registry (`us-docker.pkg.dev/kuar-demo/kuard/kuard-amd64:blue`) also returns 403.

**Replacement:** `docker.io/traefik/whoami:latest`  
Responds to HTTP requests with the pod hostname, IPs, and request headers. Sufficient for
sanity-checking routing, load balancing, and ingress/gateway config.

---

## Resources

| Kind       | Name  | Details                            |
|------------|-------|------------------------------------|
| Deployment | kuard | 1 replica, traefik/whoami, port 80 |
| Service    | kuard | NodePort 31585 → pod port 80       |

---

## Apply / teardown

```bash
# Apply
kubectl --context=kubernetes-admin@knode208-v136 apply -f kuard-svc-dep.yml

# Verify
kubectl --context=kubernetes-admin@knode208-v136 get pods,svc -n default -l app=kuard

# Smoke test (run from any cluster node)
curl http://192.168.100.208:31585/

# Teardown
kubectl --context=kubernetes-admin@knode208-v136 delete -f kuard-svc-dep.yml
```

---

## Expected output

```
Hostname: kuard-<pod-hash>
IP: 127.0.0.1
IP: 10.244.x.x
RemoteAddr: ...
GET / HTTP/1.1
...
```

---

## Next step

Phase 3: add an Envoy Gateway HTTPRoute pointing to the `kuard` service so it is reachable
via the cluster's gateway hostname rather than a raw NodePort.
