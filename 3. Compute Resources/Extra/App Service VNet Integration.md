Lets the app connect **out** to the VNet. Subnet must be dedicated and **delegated to `Microsoft.Web/serverFarms`**, same region, /26 recommended

Private access **into** the app → **Private Endpoint**. Static outbound IP → **NAT gateway**. `GatewaySubnet` is for VPN gateways only
