1. Open reportPortletTemplate.sql and add an insert statement with new reportportlet template, including description, method and FTL page to be rendered.

2. Open ReportService and create method stated in step 1.
* Parameter is always an event
* This method should call any ReadXXXX object to retrieve data from DB.
* Return Object is always ReportData
* ReportData has 2 values:
** name: name is used to render FTL page like name+".ftl". This name is also used to look up variable on FTL. You should use name as you stated on step 1 on field templatename (without FTL extension).
** value: object with data to be displayed. Structured of this obejct can be any.
