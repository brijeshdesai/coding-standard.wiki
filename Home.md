Welcome to the coding-standard wiki!				
	Sl No	Standards/Rules	Description/Examples	Remarks
	1	Does each jsp name conveys meaning about the functionality and contains all lower cases.	JSPs should be named according to the functionality they provide. 
The naming convention is to have all letters in lower case, separated by under_scrore Examples:
create_settings.jsp
search_result_page.jsp	Liferay product specific jsp naming convesion to be used
	2	Does comments follows the standards
a. Html comments are used only for html code.
b. Jsp comments are used for Jsp code.	The key thing to understand is Html comments are visible. 
They can be viewed in the client browsers Jsp comments on the other hand are not sent to the client browsers. The jsp compilers simply leave them out when compiling the jsps as servlets.	 
	3	Does the Jsp file has following  sections in standard order.	A JSP file consists of the following sections in the order they are listed:
• Opening comments
• Optional tag library directive(s)
• Optional JSP declaration(s)
• HTML and JSP code	<%-- 
/**********************************************
   *    JSP  Name     :   
   *    Doc Root Element       :   cachet-plugins/cachet-mdm-portlet/custom_jsps
   *    Calls                     :   
   *    Called By             : 
   *    Author                  :   
   *    Creation Date       :   
   *    Description         :
   *    Reviewed by         :   xxx
   *    Reviewed on         :   xx/xx/xxxx (mm/dd/yyyy) 
   *    Input Parameters    :   Variables required by this Element     
   *    Output              :   
   *    Revision History    :   
   *       Modified By  Modified Date       Reason for modification
   *       xxx        xx/xx/xxxx            xxxxxxxxxx        
**********************************************/
--%>
	4	Jsp indentation is (4) space characters rathar than Tab characters.	Indentations should be filled with four (4) space characters. Tab characters cause different interpretation in the spacing of characters in different editors and  should not be used for indentation inside a JSP page.	 
	5	Elements that display content that may change should be written as JSP.	This is because such jsp  use logic to retrieve content from the Liferay database/doclib and this are managed using JSP tags.	 
	6	Taglibs modularization	Modularize the JSPs, so that all taglib imports are modularized in one JSPs, later this can be included	 
	7	Is the standard, for every Content Server JSP file set the page type to text/html and character set to UTF8
been followed 	eg.<%@ page contentType="text/html; charset=UTF-8" %> 	 
	8	Are the reserved words  avoided	Don’t use reserved variables as variable names 	 
	9	Are your webpages designed for reuse whereever applicable	Design you web page with a modular page design strategy. Code element once and reuse at multiple places principle.	 
	10	Is the caching criteria properly handled	Use Caching to improve performance. Enable caching at a pagelet level. While coding a pagelet always ask the question “Is this pagelet a candidate for caching. If yes, is that recorded in the Content Model or not.” Cache a pagelet if the content seldom changes and if it does not contain logic that requires evaluation to work. Don’t cache if the content changes frequently. If a page is accessed frequently cache it to disk. Ensure that the corresponding parameters are included in the cache criteria.	Some remarks:
- I would't use "search<generic>" as an example, I will use better "language" variable (wildcard searches are not typically cached because they are too wide).
	11	Are you using Html image tags rathar than satellite tags	eg. Access images using <img src=”pathname”> HTML tags	This may not applicable if the requirement mandates, image to be content managed
	12	Do you have never expiring images to publish, are they placed under the doc root for your web server 	 Copy the never-expiring images to all your Doclib/CDN/Storage hosts. Place them under the doc root for your web server.	 
	13	Are the unused imports removed	Remove unused Import statements from the all JSPs	 
	14	Is external file used for javascript functions	Externalize javascript using a file.	 
	15	Are the dependencies for JSPs logged properly	Always log dependencies for JSPs 	 
	16	Are the variable  meaningfuly named	Variable naming should show the purpose for which it is used.	 
	17	Ensure modularization of templates are in sync with caching requirements	E.g. template should not render 2 diff HTML for same input params. In this case it can not be cached.	Some caching tips:
    + Do not create more than 10-15 pagelets by web page.  
    + Do not nest pagelets more then 3-5 levels depth
	18	Ensure Extra Java coding should be done only if there is no tags available	Java Scriptlets to be avoided to most extent. Use EL Expressions and JSTL to retrieve parameters. Separate rendering JSP and the JSP which involves processing logic separately	 
	19	Does the exception handling and logging mechanism properly used	While handling exceptions, after try and catch statements finally block should be given always and the error messages should be captured in log file while handling exceptions.	 
	20	Ensure hardcoding a Liferay portlet level Url in the JSP is avoided	Do not hardcode a FatWire Url in the JSP it has to be generated, or use tags to retrieve friendly url. 	 
	21	Ensure no hardcoding of values	Values to be externalized to constants or property files.	 
	22	Are the print statements avoided	Remove any sysouts/print statements in the code. Always log messages using the logger and the appropriate log levels.	 
	23	Ensure business logic is not in jsp	In general, reduce the amount of business logic in the JSP and move them to the DAO or other Java objects. Ensure clear separation of the view components, model and the business logic	 
	24	Ensure proper commenting of code as needed	Code should be properly commented	 
	25	Ensure you use JSTL wherver you can and use gsf and jstl tag libraries in all templates	Use JSTL as applicable and include the tag libraries
<%@ taglib prefix="c" uri=”http://java.sun.com/jsp/jstl/core”%>
 
	26	Ensure the code format  and indentation is proper	a. The Eclipse code formatting tool does not align code correctly
b.Indent blocks correctly and make sure you can match all tags. 

c. We have to produce valid xhtml that can be validated

d.Inline code should be clear and brackets should align
<div class=’myclass’>
   <wcs_tags>
   <h1><%=name</h1> 
</div> <!-- myclass -->	 
	27	Ensure no hardcoding of values	Target JSPs must not be hardcoded and must be retrieved through URL or Liferay way of getting the target JSPs	 
	28	Ensure Wrapper is properly used for a template	All templates should go via wrapper route. Exceptional cases can be there.	 
	29	Ensure use of utilities as required	The Utilities class extends Object. The utility methods provide an easy-to-use interface for some commonly needed functionality. Most of the methods are static. 
Eg.
StringUtils etc.,	 
	30	Make use of "insite edit" when possible and has sense	Insite editing help to edit asset data at preview time.	 
	31	Form Elements submitting non ASCCI data must include this hidden parameter:
<input type='hidden' name='_charset_'/>	 	 
	32	Do the development using a "multi-tenant" approach.	When displaying dates, numbers and currency information.
When storing and retrieving timestamps.	 
	33	Use Liferay Coding Formatter for coding standards	https://web.liferay.com/community/wiki/-/wiki/Main/Source+Formatter (For Eclipse IDE)
https://web.liferay.com/community/wiki/-/wiki/Main/Eclipse+and+Liferay+coding+conventions
 
	33	Avoid HTML Injection and XSS attacks.	Always filter the data submitted in a form before processing it.
Take special care before writing in the HTML user submitte data (form data, pagination link, etc).	 
	34	Liferay Tags	For tables displaying data, it is recommended to use the SearchContainerobject: <liferay-ui:search-iterator>	 
	35	Liferay Tags	For forms that require inputs from the users, it is best recommended to enclose the form elements inside a two-column lfr-table class (a table), with one input per row: the label being the first column and the input element being the second column. (For examples, refer to an existing Liferay JSP)	 
	36	Liferay Tags	To obtain request parameters, ParamUtil.getString(request, paramName) is recommended.	 
	37	Liferay Tags	All JSPs are to include an init.jsp - which imports the required java classes in alphabetical order.	 
	38	Liferay Tags	For actions to be performed on entities - (edit, delete, manage), it is recommended to use an alternate JSP - entity_action.jsp and include it as the last element in the SearchContainer object.	 
	39	Liferay Tags	Use of jQuery is preferred to Javascript on the client side.	 
	40	Liferay Tags	The names of forms are patternized :   <form action="<portlet:actionURL />" method="post" name="<portlet:namespace />fm"> is the recommended pattern.	 
	41	Liferay Tags	An input parameter - redirect that has <%= currentURL %> as value should be passed in all the forms along with the other input parameters, This points to the current URL and should be the redirect URL for cancel buttons typically.	 
	42	Liferay Tags	If the JSP has multiple view elements, based on conditions (read as actions), use of <c:choose> and <c:when> is recommended.	 
	43	Liferay Tags	We can use JQUERY for pagination, tabs , accordion  to display data in tabular format.	 
