# Administering Piecewise

Once the Piecewise service is deployed, the public site should be accessible
using the domain you used when configuring it. To administer the instance, login
to the web admin page at `<your-domain-here.org>/login`. You will be redirected to the `/admin` dashboard.

## Edit the Survey
Navigate to the "Form" tab. This page provides a survey builder tool that
automatically updates as you edit. In the right column, the Toolbox contains
various elements you can use. On the left is a preview of the survey. 

* To add a new survey element, drag-and-drop an item from the Toolbox into the survey.
* To edit an existing element, click the pencil icon that appears on the right
  side when hovering over it.
* To delete an existing element, click the pencil icon that appears on the right
  side when hovering over the element.

_The updated form is saved automatically when a field is added, edited, or deleted._

## Edit Settings
Navigate to the "Settings" tab to customize:

* Site Title
* Logo
* Survey welcome and thank you message
* Primary and secondary colors

Click “Save” to save changes to this section.

## Export the Survey and Test Results
Navigate to the “Data” tab, where you'll see a list of submitted results. Scroll
to the bottom of the list where you will find a link that says “Export.” Click
this link to download the latest data from the database.

The **welcome and thank you messages** are within WYSIWYG editors, and may be customized with special formatting, links, and any of the tools available in the editor. 

## Navigate Map Visualization
The Map tab provides a basic geographic visualization of several data sources:

* Test results conducted through the Piecewise instance
  * Presented as dots on the map
* Aggregated NDT data with default IP address geolocation
  * by specific United States geographies: county and census tract
  * provided by M-Lab's [NDT statistics
    API](https://github.com/m-lab/stats-pipeline/)
  * January - June 2020
* US Census
  * 2010 Decennial Census
  * 2018 5-year American Community Survey
* FCC
  * Form 477 data, latest release: June, 2020

### Filter Controls
The data presented on the map visualization lets users select county or census
tract geographies, and one data layer at a time. Data layers include:

* demographics and median income from US Census sources
* number of providers and advertised maximum speeds from the FCC
* median upload and download speeds from M-Lab's NDT test
* the percentage of NDT tests from M-Lab that support audio or video calls
  (based on published recommendations for commonly used audio/video conferencing
  applications)

Once a geography and data layer are selected, the map is updated following the
scale presented in the controls. You can invert the scale with a checkbox.

The size of the dots representing NDT tests conducted via the Piecewise
instance can be adjusted based on either the NDT measured speeds, or the FCC's
advertised maximum speeds.

### Examining Details for Specific Geographies
Clicking a specific county or tract on the map will reveal a panel on the right
side of the page with more data about the geography from all sources mentioned
above. This data can be shown as text or as tables. Below this, a summary of
tests conducted from the Piecewise instance for the selected geography are show,
and an **Export** link is provided to download these test results along with
their accompanying survey responses.
