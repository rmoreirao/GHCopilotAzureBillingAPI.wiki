# Setting Up GH Copilot with Organization linked to Azure Subscription for Billing and User Management via API

## Resources
- This is a link for the official documentation on setting up GH Copilot for Business: [Enabling and setting up GitHub Copilot for Business](https://docs.github.com/en/enterprise-cloud@latest/copilot/managing-copilot-for-business/enabling-and-setting-up-github-copilot-for-business)

## 0) Prerequisites
- A valid Github user
- Check here Prerequisites for Linking Organization to Azure Subscription - mainly special access to Azure AD: [Connecting an Azure subscription](https://docs.github.com/en/enterprise-cloud@latest/billing/managing-the-plan-for-your-github-account/connecting-an-azure-subscription#prerequisites)

## 1) Create an Organization
- Click on your user Profile, and **Your Organizations**
- Click on **New Organization**
![image](https://github.com/rmoreirao/GHCopilotAzureBillingAPI/assets/22824536/19284109-e804-455e-8f16-01be98ab20d0)
- Setup your Organization with your desired plan - use Free as default option
> Check here the difference between the plans: [Github Plans](https://github.com/organizations/plan) 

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

- Create a Team:
> https://docs.github.com/en/rest/teams/teams?apiVersion=2022-11-28#create-a-team
```
	curl -L \
	  -X POST \
	  -H "Accept: application/vnd.github+json" \
	  -H "Authorization: Bearer <Token>" \
	  -H "X-GitHub-Api-Version: 2022-11-28" \
	  https://api.github.com/orgs/rmoreiraoorg/teams \
	  -d '{"name":"Justice League","description":"A great team","permission":"push","notification_setting":"notifications_enabled","privacy":"closed"}'

	// Receive the ID of the Team in the Response:	
		{
			"name": "Justice League",
			"id": 8492943,
			...
		}
```
- Add the Team to the CfB subscription for an Organization
> https://docs.github.com/en/rest/copilot/copilot-for-business?apiVersion=2022-11-28#add-teams-to-the-copilot-for-business-subscription-for-an-organization
```
	curl -L \
	  -X POST \
	  -H "Accept: application/vnd.github+json" \
	  -H "Authorization: Bearer <Token>" \
	  -H "X-GitHub-Api-Version: 2022-11-28" \
	  https://api.github.com/orgs/rmoreiraoorg/copilot/billing/selected_teams \
	  -d '{"selected_teams":["Justice League"]}'
```
- Invite User to Join Organization and Team
> https://docs.github.com/en/rest/orgs/members?apiVersion=2022-11-28#create-an-organization-invitation
```
	curl -L \
	  -X POST \
	  -H "Accept: application/vnd.github+json" \
	  -H "Authorization: Bearer <Token>" \
	  -H "X-GitHub-Api-Version: 2022-11-28" \
	  https://api.github.com/orgs/rmoreiraoorg/invitations \
	  -d '{"email":"rmoreirao@microsoft.com","role":"direct_member","team_ids":[138203066]}'
```
- Check that the Team is correctly added for GitHub Copilot
<img width="656" alt="image" src="https://github.com/rmoreirao/GHCopilotAzureBillingAPI/assets/22824536/93ff0b65-f257-4587-a2f8-04f166b3eb9b">

## 99) Other Recommendations
- Manage Access Management by creating Teams and assigning the developers to the Teams.
- Enable Two-Factor authentication for your Organization on ***Authentication Security** tab from **Organization Settings**
- Also take into consideration the scenarios where people are leaving the organization or moving to a different team
> The best solution for this is to connect your GitHub Organization with your Idp (ex.: Azure AD) - you need GHE for that. If you are not using GHE, you can still automate it by integration your Idp (ex.: Azure AD) with Github APIs via workflows

## Reference Resources:
- https://docs.github.com/en/enterprise-cloud@latest/billing/managing-the-plan-for-your-github-account/connecting-an-azure-subscription
- https://learn.microsoft.com/en-us/azure/active-directory/manage-apps/grant-admin-consent?pivots=portal#prerequisites
- https://docs.github.com/en/rest/copilot/copilot-for-business?apiVersion=2022-11-28
