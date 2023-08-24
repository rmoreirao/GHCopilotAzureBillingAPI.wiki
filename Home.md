# Setting Up GH Copilot with Organization linked to Azure Subscription for Billing and User Management via API

## 0) Prerequisites
- A valid Github user
- Check here Prerequisites for Linking Organization to Azure Subscription - mainly special access to Azure AD: [Connecting an Azure subscription](https://docs.github.com/en/enterprise-cloud@latest/billing/managing-the-plan-for-your-github-account/connecting-an-azure-subscription#prerequisites)

## 1) Create an Organization
- Click on your user Profile, and **Your Organizations**
- Click on **New Organization**
![image](https://github.com/rmoreirao/GHCopilotAzureBillingAPI/assets/22824536/19284109-e804-455e-8f16-01be98ab20d0)
- Setup your Organization with your desired plan - check here the difference between the plans: [Github Plans](https://github.com/organizations/plan) 

## 2) Linking billing of your Organization with an Azure Subscription
- Go to your **Organization Settings**
- Click on **Billing and plans**
- On the **Metered billing via Azure** section, click on **Add Azure Subscription**
> Check here the Prerequisites to Allow Access to the Azure Subscription: [Connecting an Azure subscription](https://docs.github.com/en/enterprise-cloud@latest/billing/managing-the-plan-for-your-github-account/connecting-an-azure-subscription#prerequisites)
- Click on **Enable** button to enable "Metered billing via Azure" - with this, billing from GH Copilot will billing via the Azure Subscription

## 3) Enabling GH Copilot for Business
- From your **Organization Settings**, click on "Copilot"
- Click on **Enable GitHub Copilot**
- Select users you would like to onboard to GH Copilot
> Suggestion is to select "Purchase for selected teams/users" to facilitate User Access management

## 4) Onboard Users to GitHub Copilot using API
- https://docs.github.com/en/rest/copilot/copilot-for-business?apiVersion=2022-11-28

## 99) Other Recommendations
- Manage Access Management by creating Teams and assigning the developers to the Teams.
- Enable Two-Factor authentication for your Organization on ***Authentication Security** tab from **Organization Settings**


## Reference Resources:
- https://docs.github.com/en/enterprise-cloud@latest/billing/managing-the-plan-for-your-github-account/connecting-an-azure-subscription
- https://learn.microsoft.com/en-us/azure/active-directory/manage-apps/grant-admin-consent?pivots=portal#prerequisites
- https://docs.github.com/en/rest/copilot/copilot-for-business?apiVersion=2022-11-28
