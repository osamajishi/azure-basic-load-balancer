# Load Balancing Two IIS Servers with an Azure Load Balancer

## Objective

Deploy an Azure Load Balancer with a public frontend IP, backend pool, health probe, and load-balancing rule across two Windows virtual machines in an availability set, then validate traffic reaching both backend servers.

## Resources Created

- Load balancer `BasicLB`, Standard tier, East US
- Frontend public IP address `myPublicIP`, `52.226.101.245`
- Virtual network `net1` with address space `10.1.0.0/16`
- Subnet `myBackendpool` with address prefix `10.1.0.0/24`
- Availability set `AvailabilitySet`, 2 fault domains and 2 update domains
- Windows virtual machines `vm1` and `vm2`, Standard B2s

![Resource group resources](images/01-resource-group-resources.png)

## Implementation

### 1. Review the virtual network

Reviewed `net1` and the `myBackendpool` subnet hosting the backend virtual machines.

![Virtual network overview](images/02-virtual-network-overview.png)

### 2. Deploy the load balancer

Configured `BasicLB` with frontend public IP address `52.226.101.245`, backend pool `myBackendPool` with 2 virtual machines, load-balancing rule `LBRule` on TCP port 80, and health probe `Probe` on TCP port 80.

![Load balancer overview](images/03-load-balancer-overview.png)

### 3. Install IIS on the backend virtual machines

Connected to `vm1` and `vm2` over Remote Desktop and installed the Web Server (IIS) role so both machines could answer HTTP requests.

![Test IIS on VM1](images/04-test-iis-vm1.png)

![Test IIS on VM2](images/05-test-iis-vm2.png)

### 4. Verify the backend virtual machines

Reviewed both virtual machines in the portal. `vm1` used private IP address `10.1.0.4` and `vm2` used private IP address `10.1.0.5`.

![VM1 overview](images/06-vm1-overview.png)

![VM2 overview](images/07-vm2-overview.png)

## Validation

Browsed to `http://52.226.101.245/default.html` through the load balancer frontend. Requests were served by both backend machines, returning the Machine 1 and Machine 2 pages and confirming load-balanced traffic distribution.

![Validate load balancer Machine 1](images/08-validate-load-balancer-machine1.png)

![Validate load balancer Machine 2](images/09-validate-load-balancer-machine2.png)

## Key Learnings

- Azure Load Balancer frontend IP configuration
- Backend pools, health probes, and load-balancing rules
- Availability sets for backend virtual machines
- Installing IIS for HTTP backend testing
- Validating Layer 4 traffic distribution
