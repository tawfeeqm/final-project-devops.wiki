# Terraform
- Create cluster.
- Node group
- Security group.
- Subnets.
- VPC
- etc
- The Pods will be using CoreDNS to communicate with each other. 
- Cluster Autoscaler will be in charge of scaling the app up/down.

It will be responsible for setting up the infrastructure, then we move to
# Ansible
- Set up Sonarqube.
- Set up cAdvisor.
- Set up Prometheus.
- Set up Grafana.

This step will be executed in the build phase by running the playbook.

# Sonarqube
- Test the code before deploying it.

# Manifests
- Configure runner to use kubectl/eksctl.

# Create the CI/CD file
- Include all of the above.
- Apply manifests.