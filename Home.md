# Terraform
- Create cluster.
- Node group
- Security group.
- Subnets.
- VPC
- etc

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
- Apply the manifests. 