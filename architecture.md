```mermaid
flowchart TD;
  Inbound --> FakeDNS;
  FakeDNS --> Hosts;
Hosts --> Shunt;
  Shunt --> Resolver;
  Shunt --> Statistics;
  Statistics --> Outbound;
  Outbound --> Resolver;
  Outbound --> Network;
  Resolver --> FakeDNS;
```