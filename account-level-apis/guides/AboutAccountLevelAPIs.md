# About Account Level APIs

Wix's account level APIs enable developers to access and manage account level functionality, including sites, domains, team members, Premium products, and tools for partners, such as reselling Wix services and transferring sites between accounts.

Accounts are particularly useful when a business employs multiple staff members who all should have access to and permissions to manage one or more sites created for the business, and when a design company creates and designs sites for clients. In these cases, creating a team and sharing account access with the relevant users allows them access to account-level (domains, payment and billing info, etc.) and site-level data. This allows the right people to edit the relevant sites and other account assets to get their work done and keep sites and businesses running smoothly.  

Account owners can use roles to limit team members’ access to various tasks and/or interfaces of the account (for example, blocking access to specific sites or blocking access to adding features that require payment). See [Managing Your Team](https://support.wix.com/en/article/wix-studio-managing-your-team) and [Wix Enterprise: About Team Management](https://support.wix.com/en/article/wix-enterprise-about-team-management) for more information.

The Account Level APIs include:

- [Sites](https://dev.wix.com/docs/api-reference/account-level/sites/introduction): Create sites and headless projects, retrieve site details, organize sites into folders, and perform actions such as publishing a site.
- [Accounts](https://dev.wix.com/docs/api-reference/account-level/accounts/about-accounts): Create Wix accounts that are child accounts of your account. Only companies with a signed contract with Wix can use this API.
- [Resellers](https://dev.wix.com/docs/api-reference/account-level/resellers/introduction): Offer paid Wix services to your customers as a reseller, and create, retrieve, and cancel the packages of services you sell.
- [Domains](https://dev.wix.com/docs/api-reference/account-level/domains/introduction): Search for available domains, connect external domains to Wix, assign domains to sites, manage DNS settings, and check whether a domain can be transferred to Wix.
- [B2B Site Management](https://dev.wix.com/docs/api-reference/account-level/b2b-site-management/introduction): Transfer sites between accounts, so that partners can manage their clients' sites.
- Enterprise: Work with the sites and content of a Wix Enterprise account:
  - [Approvals Workflow](https://dev.wix.com/docs/api-reference/account-level/enterprise/approvals-workflow/archive-info-v1/introduction): Keep a record of what a site showed its visitors over time, by capturing its pages when approved changes go live.
  - [CMS Compliance](https://dev.wix.com/docs/api-reference/account-level/enterprise/cms-compliance): Submit CMS publishing and unpublishing actions for review, and approve or reject them.
  - [Site Management](https://dev.wix.com/docs/api-reference/account-level/enterprise/site-management/introduction): Take a published site offline, and install your own SSL certificates on a site's domains.
- [Channels](https://dev.wix.com/docs/api-reference/account-level/channels/introduction): Refer your own users to Wix as a partner integration, known as a Channel, and link their Wix accounts to your Channel account. Your account must be set up by Wix as a Channel organization account.
- Studio Workspace: Manage your work as an agency or freelancer that creates sites for clients:
  - [Partner Profiles](https://dev.wix.com/docs/api-reference/account-level/studio-workspace/partner-profile-v1/introduction): Manage a partner's public profile, which showcases their work in places such as the Partner Directory and the Wix Marketplace.
  - [Content Collector](https://dev.wix.com/docs/api-reference/account-level/studio-workspace/content-collector): Create intake forms that gather project information from a partner's clients.
  - [Earnings](https://dev.wix.com/docs/api-reference/account-level/studio-workspace/earnings/introduction): Retrieve the revenue share a partner earned and the payouts made to them.
  - [Certifications](https://dev.wix.com/docs/api-reference/account-level/studio-workspace/certifications/about-the-certifications-apis): Retrieve the Wix Academy certifications that accounts and their users hold.
  - [Marketplace](https://dev.wix.com/docs/api-reference/account-level/studio-workspace/marketplace/about-the-marketplace-api): Manage a provider's projects with clients in the Wix Marketplace, and pause or resume the leads the provider receives.
  - [Feedback](https://dev.wix.com/docs/api-reference/account-level/studio-workspace/feedback/introduction): Collect comments that reviewers, such as clients, pin to a site's pages, and manage those comments.
  - [Partners Program](https://dev.wix.com/docs/api-reference/account-level/studio-workspace/partners-program/introduction): Retrieve a partner's level, points, and achievements in the Wix Partners Program.
  - [Templates](https://dev.wix.com/docs/api-reference/account-level/studio-workspace/template-v1/introduction): Turn sites into reusable templates, create sites from them, and publish them for other Wix accounts to use.
- [Taxonomy](https://dev.wix.com/docs/api-reference/account-level/taxonomy): Get recommendations for business terms.
- Premium: Work with the Premium products an account pays for or can purchase:
  - [Premium Platform](https://dev.wix.com/docs/api-reference/account-level/premium/premium-platform/core-services/premium-asset-v2/introduction): Retrieve the Premium products an account pays for, such as Premium plans, domains, and Business Email, and their billing details.
  - [Business Email](https://dev.wix.com/docs/api-reference/account-level/premium/business-email/introduction): Check which Google Workspace products an account can purchase for its domains, such as Business Email, and retrieve details about the Google Workspace on a domain.
- [User Management](https://dev.wix.com/docs/api-reference/account-level/user-management/introduction): Invite Wix users to an account as team members or to a site as collaborators, and manage their roles.
- [AI Credits](https://dev.wix.com/docs/api-reference/account-level/ai-credits/introduction): Retrieve an account's balance of AI credits, which pay for AI-powered features on Wix.
- [Git Codestore](https://dev.wix.com/docs/api-reference/account-level/git-codestore/introduction): Download and upload the code in the Git repository of an app's managed project as a ZIP file, so you can work on it outside Wix.

## Intended audience
Wix’s Account Level APIs are intended to support the following types of customers:

- **Agencies and Freelancers**: Web professionals who create, manage, and maintain sites, apps, and other digital assets for their clients. They use Wix Studio from the account-level workspace. Those who join the Partner Program are also considered Wix Partners. 
- **Channel Partners**: Wix works with 2 types of Channel partners:
  - **Do it yourself (DIY)**: Businesses that resell Wix subscriptions, funneling customers directly into Wix’s site creation flow, to build a site for themselves with unique reseller attributes. These businesses don’t require edit access to the customer’s sites.
  - **Do it for me (DIFM)**: Businesses that create, manage, and maintain Wix sites in large numbers for their customers.
- **Enterprise Partners**: Large businesses and organizations that need advanced features and support to build and maintain their websites. 

## Authorization strategies for account level APIs
The identities each API in this category supports vary. APIs that support API keys use the [admin access with API key strategy](https://dev.wix.com/docs/api-reference/articles/authentication/about-identities#api-key-admin). Some methods accept an authenticated Wix user instead or as well, some read methods don't require authentication, and the [Git Codestore API](https://dev.wix.com/docs/api-reference/account-level/git-codestore/introduction) doesn't support API keys at all. Check each API's introduction and method descriptions for the identities it supports.    

To learn how to implement the API key strategy for headless projects and apps, see [Create a Client with an API Key](https://dev.wix.com/docs/api-reference/articles/authentication/api-keys/make-api-calls-with-an-api-key).  

To learn how to implement the API key strategy for channel and enterprise partners , see the ApiKeyStrategy in [About the Wix Client](https://dev.wix.com/docs/sdk/articles/work-with-the-sdk/about-the-wix-client).  

### About API keys
API keys are authentication tools that account owners and co-owners can create, enabling them and any developers they share the key with to make API calls at the account and site levels. 

If you are an account owner or co-owner, you can create and manage [API keys](https://support.wix.com/en/article/about-wix-api-keys) in the [API Keys Manager](https://manage.wix.com/account/api-keys), where you can assign a set of permissions that determine the types of APIs the key can access.

![API Keys Manager](./../../media/APIKeysManager.jpg)

## Terminology
- **Account**: A collection of Wix assets, such as sites, domains, and premium plans, managed by one or more Wix users.
- **API key**: An account level authentication key, passed in the authorization header of API calls.
- **Role**: A defined type of access that an identity has on a specific site or account. Wix provides several predefined roles, such as co-owner, website manager, and website designer. Account owners and co-owners can also define custom roles.
- **Team member**: A Wix user that has been added to an account, with access to one or more sites and other assets. A single Wix user can be a team member in multiple accounts.
