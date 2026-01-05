1. Infrastructure as Code Prevents Costly Mistakes
Using Terraform to provision all AWS resources taught me the importance of reproducibility and consistency.
I learned that defining networking, security groups, and EC2 instances in code eliminates configuration drift and makes rebuilding the environment fast and reliable.

2. Separation of Public and Private Resources Improves Security
By placing only the web server in the public subnet and keeping the Ansible Controller and Monitoring Server private, I learned how network isolation significantly reduces attack surface.

3. Centralized Configuration Management Is Critical
Running all automation from a dedicated Ansible Controller showed me the value of centralized management.
I learned that Ansible should never be run from target servers, and SSH access should be controlled and minimal.

4. Docker Simplifies Deployment but Requires Proper Permissions
While installing Docker, I encountered permission issues when running Docker commands as a non-root user.
This taught me how Linux user groups work and why session reloading is necessary after modifying group memberships.

5. Monitoring Is Not Optional — It’s a Requirement
Setting up Prometheus and Grafana helped me understand how critical observability is in real systems.
I learned how metrics flow from Node Exporter to Prometheus and how Grafana visualizes real-time performance data.

6. Secure Access Matters More Than Convenience
Using Cloudflare Tunnel instead of exposing Grafana publicly taught me how modern zero-trust access works.
I learned that services can be securely published without opening inbound firewall ports or assigning public IPs.

7. Documentation Is Part of the System
Publishing documentation via GitHub Pages showed me that documentation is not an afterthought.
Clear URLs, architecture explanations, and step-by-step details are just as important as the infrastructure itself.