## How to review Pull Requests that include terraform changes.

Select Details to the right of Terraform Checks / check-terraform-formatting (pull_request)

<img width="1119" alt="Screenshot 2024-05-02 at 6 43 04 AM" src="https://github.com/CDCgov/prime-simplereport/assets/150187231/46ba0f7c-dd1a-41b3-92b2-141ec5472529">




Select terraform-plan on the left, then select Terraform Plan Prod to look at the resources that will be modified for the PR

<img width="1186" alt="Screenshot 2024-05-09 at 11 12 18 AM" src="https://github.com/CDCgov/prime-simplereport/assets/150187231/e6a6009e-1b03-480f-9538-d46a60a282aa">




This is the key for Terraform actions, these symbols beside resources will explain the actions that will be applied once the `terraform apply` command is ran 

<img width="868" alt="Screenshot 2024-05-09 at 11 14 43 AM" src="https://github.com/CDCgov/prime-simplereport/assets/150187231/0165f5ce-b112-4867-be81-0f83df48798a">


While reviewing the terraform plan, ensure the resources modified match the resources the PR owner identified in the PR Testing section

For example in the Testing Section of the PR, `module.app_gateway.azurerm_application_gateway.load_balancer` should be updated in place

![Screenshot 2024-05-09 at 12 04 11 PM](https://github.com/CDCgov/prime-simplereport/assets/150187231/21c621a1-ff60-4d6d-85ed-7a40729c294b)


Search for the module in the logs and you will see this matches the PR testing section so this resources change has been verified 

![Screenshot 2024-05-09 at 12 07 05 PM](https://github.com/CDCgov/prime-simplereport/assets/150187231/9732e8fb-98bd-443d-9ee7-2ffc423f4b94)


If there is a resource modification that was not identified in the PR Testing section, annotate this in your PR comments so the owner can double check that this is not an unintentional change that was introduce with the code

## How to test access to the app service:

1. go to the app service in Azure
2. click networking
3. Visit IP labeled `Inbound Address`, it should result in a 404.

Additionally, on the same networking page:

1. click the link for the `Public network access` which will take you to the `Access Restrictions`
2. Check that we only allow access from that environments load balancer.