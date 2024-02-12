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
| Administrator | Homepage, Clusters Profiles (and sub-pages), Smart Meters (and sub-pages), Assignments, Daily Tip, Profile |
| Energy Expert | Homepage, Clusters Profiles (and sub-pages), Smart Meters (and sub-pages), Assignments, Profile |
| Consumer | Homepage, Daily Tip, Profile |

# User Interface (UI)

## Sign-In page

This front-end application is fully integrated with **I-NERGY's Security Framework**, which is based on **Keycloak**, an open-source identity and access management solution. Thus, upon trying to access the platform without being logged-in, it automatically navigates the users to the common sign-in page (as illustrated below) created for the needs of the project.

![Sign-In Page](https://gitlab.epu.ntua.gr/i-nergy/ecp_dashboard/-/wikis/uploads/134696ef3b121bb2cdb326cf15485e9e/image.png)

## Homepage

After successful login, users will land on the homepage. Using the side menu users have the option to navigate, depending on their role, to the following pages: **a) Homepage**, **b) Clusters profiles**, **c) Smart meters**, **d) Assignments**, **e) Daily Tip**, **f) My Profile** as well as to use the **Sign Out** tab to log out. The aforementioned pages, as well as the page-role-policies are described below.

## Smart meters page

Users with access to the smart meters page include both **Administrators** and **Energy Experts**. On this page users can view the smart meters involved in the VPP along with information of their type. Specifically, information available for smart meters includes (as illustrated below):

* **Device ID**: Smart meter’s identification number
* **Contractual Power**: Smart meter’s contractual power in KW
* **Production**: Smart meter’s nominal generation power capacity in KW
* **Type**: Smart meter’s installation category

![Smart meters page](uploads/d3199d075c6a9eec552f3aa31d5b69bf/image.png)

By expanding the **_Add new Smart Meter_** area (illustrated below) users are able to register a new smart meter in **FlexDR** by filling in the Smart Meter’s details in the displayed form.

![Add new Smart Meter](uploads/fb9030830b383fe2e72ef326019d2364/image.png)

In case users need to make modifications to any of the smart meter's information or remove it, they can achieve this through the **_EDIT_** and **_DELETE_** buttons, respectively. Moreover, if users wish to access the next day's predicted load profile for a smart meter, they can utilize the **_DAY AHEAD_** button, as illustrated below. The information presented follows the layout described in the following [**"Assignments page"**](https://gitlab.epu.ntua.gr/i-nergy/consumption-flexibility-prediction-dashboard/-/wikis/FlexDR-main-graphical-user-interface-(UI)-Wiki#assignments-page).

![Day Ahead](uploads/10aae8ccd10b50f1c2a5b31418cf4496/image.png)

## Clusters Profile page

This page offers **Administrators** and **Energy Experts** the ability to create new cluster profiles or modify existing ones. The concept behind a cluster profile is to group together multiple load profiles identified by the AI model. If similarities exist between these profiles, Energy Experts, based on their expertise, can simplify and merge the load profiles for better management and analysis.

![Clusters Profile page](uploads/aa49572bc95d5de76054e91f2a3acc21/image.png)

By selecting the desired cluster profile in the drop-down menu **(1)**, users are able to see its description **(3)** where usually the rationale behind grouping the load profiles (clusters) identified by the algorithm is described. Users can expand the clusters areas to preview their load curves. The last section **(4)** of the page includes the suitable recommendation for this cluster profile. Users are able at this stage to use one of the action buttons **(2)** to **remove**, **edit** or **add** a new cluster profile.

## Edit Cluster page

By clicking the **EDIT** button in the previous, [**"Clusters Profile page"**](https://gitlab.epu.ntua.gr/i-nergy/consumption-flexibility-prediction-dashboard/-/wikis/FlexDR-main-graphical-user-interface-(UI)-Wiki#clusters-profile-page), the users are navigated to a new page where they are able to modify the text inputs of the areas related to the cluster profile and its associated recommendation, as illustrated below.

## Add Cluster page

When users try to create a new cluster profile by using the **ADD NEW** button in the [**"Clusters Profile page"**](https://gitlab.epu.ntua.gr/i-nergy/consumption-flexibility-prediction-dashboard/-/wikis/FlexDR-main-graphical-user-interface-(UI)-Wiki#clusters-profile-page), they will be navigated to this page, where the form shown below is displayed. At this point users should choose one of the existing clustering models which will form the basis for this configuration. In this manner, the load profiles (clusters) that are identified by the selected model will be retrieved and be available for selection for this profile.

## Assignments page

This page provides **Administrators** and **Energy Experts** with the ability to view the assignments related to smart meters within the VPP. In this context, an assignment refers to the predicted load profile (cluster) associated with a particular smart meter. It's important to note that a single cluster profile can be comprised of multiple load profiles. As such, the Assignment page presents details about the matched cluster profile determined by the prediction process.

This page showcases the predictions in a tabular format, with columns including:

* The date associated with the prediction.
* The device ID of the smart meter.
* The category (type) of the smart meter.
* The predicted load profile (cluster).
* A short description of the matched cluster profile.

![Assignments page](uploads/4489825468d333516886602ee5c51b38/image.png)

Users can conduct a thorough examination of a specific assignment by utilizing the **DETAILS** button.

The details corresponding to an assignment contains:

* ML Model Information
* Smart Meter's Details
* Matched Cluster Profile Details

## Daily Tip page

This page aims to provide the user interface where the **Consumers** involved in the VPP are able to see the FlexDR’s recommendation, in order to consider taking an action towards enhancing the network’s flexibility.

## User Profile

In this page all the information about the user is enlisted. This information derive from the platform's integration with the project's Security Framework and contain the **username**, the **user roles**, and the **name** of the user.

![User Profile](uploads/2421239e2f5a1abf146d8c80a90ac2e4/image.png)