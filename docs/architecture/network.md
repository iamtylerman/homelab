# Following a request through the cluster

[Network diagram](../../diagrams/network.md)

Consider a client opening `https://dashboard.example.invalid`. The hostname and the diagram address are documentation examples.

1. A client resolves the application name to the ingress service address. MetalLB advertises the service on the local network using layer 2.
2. Traefik receives HTTPS on the LoadBalancer Service. The requested hostname selects the certificate and ingress route.
3. The route points to a Kubernetes Service. Ready endpoints identify the eligible backend pods. Calico provides pod connectivity with VXLAN encapsulation across nodes.
4. The application applies its own access controls. Possession of a trusted server certificate does not authorize the client.

## Trust and diagnosis

cert-manager reconciles certificate resources through a private CA issuer. Clients need the appropriate trust anchor. In the December review, the issuer and all four observed certificate resources reported Ready. The three observed Ingress resources selected Traefik. Certificate count and route count differ because certificate resources can serve other purposes.

I separate a TLS failure from a routing failure by checking name resolution, service advertisement, certificate hostname and chain, route selection, and finally ready endpoints. I preserve certificate validation during diagnosis. TLS termination at ingress alone provides no evidence of encryption on every internal hop.
