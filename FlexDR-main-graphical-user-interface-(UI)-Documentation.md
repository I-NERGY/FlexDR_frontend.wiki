This is the Wiki page of the **FlexDR** user interface. An analytical description of all the available functionalities is provided, along with representative screenshots of the actual implementation.

The **FlexDR** runs by default on port 3000. However, this can be modified by the user.

The AI-based web application, named FlexDR, is powered by a clustering model which identifies the load profiles within a Virtual Power Plant (VPP) of 54 smart meters, enabling operators to suggest actions to users in the side of smart meters based on their forecasted load and the predicted load profile in order to increase flexibility of the network. In brief, FlexDR comprises three main functionalities:

- Short-term load and generation forecasting to predict the day-ahead user behaviour.
- Electrical time series clustering to perform prosumers profiling based on the provided forecasts.
- A smart and flexible recommendation engine that suggests appropriate demand response actions to prosumers, based on the cluster they belong to.

A more detailed description follows.

# User Roles and Allowed Pages

Before proceeding to the User Interface, a table presenting the pages each user can access is shown.

| User Role | Pages |
|-----------|-------|
| Administrator | [Homepage](#homepage), [Clusters Profiles (and sub-pages)](#clusters-profile-page), [Smart Meters (and sub-pages)](#smart-meters-page), [Assignments](#assignments-page), [Daily Tip](#daily-tip-page), [Profile](#user-profile) |
| Energy Expert | [Homepage](#homepage), [Clusters Profiles (and sub-pages)](#clusters-profile-page), [Smart Meters (and sub-pages)](#smart-meters-page), [Assignments](#assignments-page), [Profile](#user-profile) |
| Consumer | [Homepage](#homepage), [Daily Tip](#daily-tip-page), [Profile](#user-profile) |

# User Interface (UI)

## Sign-In page

This front-end application is fully integrated with **I-NERGY's Security Framework**, which is based on **Keycloak**, an open-source identity and access management solution. Thus, upon trying to access the platform without being logged-in, it automatically navigates the users to the common sign-in page (as illustrated below) created for the needs of the project.

![Sign-In Page](https://github.com/I-NERGY/FlexDR_frontend/assets/42711392/66e30a8f-5198-45e2-b762-f3848d64bc24)

## Homepage

After successful login, users will land on the homepage. Using the side menu users have the option to navigate, depending on their role, to the following pages: **a) Homepage**, **b) Clusters profiles**, **c) Smart meters**, **d) Assignments**, **e) Daily Tip**, **f) My Profile** as well as to use the **Sign Out** tab to log out. The aforementioned pages, as well as the page-role-policies are described below.

![Homepage](https://github.com/I-NERGY/FlexDR_frontend/assets/42711392/1c5fe66e-11ed-405c-95fd-0089ca692ff6)

## Smart meters page

Users with access to the smart meters page include both **Administrators** and **Energy Experts**. On this page users can view the smart meters involved in the VPP along with information of their type. Specifically, information available for smart meters includes (as illustrated below):

* **Device ID**: Smart meter’s identification number
* **Contractual Power**: Smart meter’s contractual power in KW
* **Production**: Smart meter’s nominal generation power capacity in KW
* **Type**: Smart meter’s installation category

![Smart meters page](https://github.com/I-NERGY/FlexDR_frontend/assets/42711392/5dd52282-e381-4841-a3c7-4de3d9c2acb3)

By expanding the **_Add new Smart Meter_** area (illustrated below) users are able to register a new smart meter in **FlexDR** by filling in the Smart Meter’s details in the displayed form.

![Add new Smart Meter](https://github.com/I-NERGY/FlexDR_frontend/assets/42711392/06068a5b-88bf-45da-8e67-b060495d1b6b)

In case users need to make modifications to any of the smart meter's information or remove it, they can achieve this through the **_EDIT_** and **_DELETE_** buttons, respectively. Moreover, if users wish to access the next day's predicted load profile for a smart meter, they can utilize the **_DAY AHEAD_** button, as illustrated below. The information presented follows the layout described in the following [**"Assignments page"**](#assignments-page).

![Day Ahead](https://github.com/I-NERGY/FlexDR_frontend/assets/42711392/8aaee9d8-6868-4f27-a481-b90d3924b27c)

## Clusters Profile page

This page offers **Administrators** and **Energy Experts** the ability to create new cluster profiles or modify existing ones. The concept behind a cluster profile is to group together multiple load profiles identified by the AI model. If similarities exist between these profiles, Energy Experts, based on their expertise, can simplify and merge the load profiles for better management and analysis.

![Clusters Profile page](https://github.com/I-NERGY/FlexDR_frontend/assets/42711392/ee597e84-fece-4066-a29c-7e8b993cfdd4)

By selecting the desired cluster profile in the drop-down menu **(1)**, users are able to see its description **(3)** where usually the rationale behind grouping the load profiles (clusters) identified by the algorithm is described. Users can expand the clusters areas to preview their load curves. The last section **(4)** of the page includes the suitable recommendation for this cluster profile. Users are able at this stage to use one of the action buttons **(2)** to **remove**, **edit** or **add** a new cluster profile.

## Edit Cluster page

By clicking the **EDIT** button in the previous, [**"Clusters Profile page"**](#clusters-profile-page), the users are navigated to a new page where they are able to modify the text inputs of the areas related to the cluster profile and its associated recommendation, as illustrated below.

![Edit Cluster page](https://github.com/I-NERGY/FlexDR_frontend/assets/42711392/4ad2a6ac-5fc3-4c2a-af15-cfbf514de2cb)

## Add Cluster page

When users try to create a new cluster profile by using the **ADD NEW** button in the [**"Clusters Profile page"**](#clusters-profile-page), they will be navigated to this page, where the form shown below is displayed. At this point users should choose one of the existing clustering models which will form the basis for this configuration. In this manner, the load profiles (clusters) that are identified by the selected model will be retrieved and be available for selection for this profile.

![Add Cluster page](https://github.com/I-NERGY/FlexDR_frontend/assets/42711392/e5577ffb-69f7-41ce-a93d-df7b6add99d6)

## Assignments page

This page provides **Administrators** and **Energy Experts** with the ability to view the assignments related to smart meters within the VPP. In this context, an assignment refers to the predicted load profile (cluster) associated with a particular smart meter. It's important to note that a single cluster profile can be comprised of multiple load profiles. As such, the Assignment page presents details about the matched cluster profile determined by the prediction process.

This page showcases the predictions in a tabular format, with columns including:

* The date associated with the prediction.
* The device ID of the smart meter.
* The category (type) of the smart meter.
* The predicted load profile (cluster).
* A short description of the matched cluster profile.

![Assignments page](https://github.com/I-NERGY/FlexDR_frontend/assets/42711392/b0aa22f4-586f-4ae8-a202-fa9495f06187)

Users can conduct a thorough examination of a specific assignment by utilizing the **DETAILS** button.

The details corresponding to an assignment contains:

* ML Model Information
* Smart Meter's Details
* Matched Cluster Profile Details

![Assignments page details](https://github.com/I-NERGY/FlexDR_frontend/assets/42711392/d8af6dee-ae53-451c-8d9e-8858f5a1092b)

## Daily Tip page

This page aims to provide the user interface where the **Consumers** involved in the VPP are able to see the FlexDR’s recommendation, in order to consider taking an action towards enhancing the network’s flexibility.

![Daily Tip page](https://github.com/I-NERGY/FlexDR_frontend/assets/42711392/07f04c0c-3d65-43db-b6d6-ffbe457c6f6d)

## User Profile

In this page all the information about the user is enlisted. This information derive from the platform's integration with the project's Security Framework and contain the **username**, the **user roles**, and the **name** of the user.

![User Profile page](https://github.com/I-NERGY/FlexDR_frontend/assets/42711392/ca6e847b-5d9d-4ef1-a0b6-5479d14fb91a)

## Deployment Instructions

For instructions regarding the deployment of the **FlexDR** UI, please refer to the [README.md](https://github.com/I-NERGY/FlexDR_frontend) file.

