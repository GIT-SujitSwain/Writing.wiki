•	Find and fix any grammar, punctuation, or other errors in the following paragraph
Digital Transformation is a buzzword that has taken the manufacturing industry by storm. But the fact remains that technology has always been at the forefront of progress in factory improvements and has led to the transformation of shop floors into giant digital machines. Adoption trends of various technologies validated it during these years. As manufacturers learn to tackle the new pandemic situation along with the ever-increasing pressure to reduce costs and enhance quality, digitalization offers substantial opportunities for faster recovery, robust growth, and greater productivity. Different manufacturing companies are at various levels of digital maturity by their level of digital adoption. The variations in digital adoption highlight that beginners and learners have considerable room to progress toward the next level of maturity on the digital spectrum, which calls for focused thinking on the depth and breadth of digital solutions. As manufacturing industries stride towards truly digital and optimized shopping floors, we will delve into the one key ingredient that sets the successfully transformed ones apart from the laggards, which is a well-articulated and holistic Digital Strategy.
•	Write a short passage that compares and contrasts feature-based writing vs. task-based writing with examples of the appropriate application of each.
Feature-based Writing
Feature-based writing is product-centric and explains all the features the product has. If you want a piece of information to perform a task, you explore the related content first. If you are well aware of the feature distribution and product structure, then only it is easy to navigate to the required topic. In this writing style, you arrange concept and task topics according to the feature.
Example of TOC:
Testsigma Dashboard
Test Cases
Overview
Test case Creation
Element
Overview
Element Creation
Test Data Profile
Overview
Test Data Profile Creation
Task-based Writing
Task-based writing is user-centric and explains how to perform a task. If you want a piece of information to execute a task, you can get it under a “How to…” heading. Even if you are new to a complex product, you can easily navigate to the required topic. In this writing style, you arrange the concept and task topics separately.
Example of TOC:
Testsigma Dashboard
Test Cases
Element
Test Data Profile
How to create a test case?
How to create an element?
How to create a Test Data Profile?
•	Describe when to use a table to organize information; include two instances of when not to use a table.
The use of tables, charts, lists, graphics, and videos is the technique to convey to the user a set of information in the least possible time and attention.
A table for a piece of similar and complex information makes it easier to convey to the user. Users can get information from the tables following the rows and columns. So, place information that identifies the contents of a row in the leftmost column of the table. Similarly, make the table heading row precise for usability.
If the information is straight and less, procedures, or a description with no common element, then do not use tables. It gives a complex look and needs more attention from the user.
•	Describe the difference between an ordered list and an unordered list. Provide an example of each.
Use the ordered list when you write a procedure, and the steps are sequential. An unordered list presents that the user can pick any object or step without considering the order.
Example:
Prerequisites
To integrate Jira with Testsigma, you need:
•	Account URL - Jira Account URL of your organization. For Example, https://yourcompany.atlassian.net/
•	Username - Your account username/email
•	API Key - You can refer to [Find Your API Token](https://support.atlassian.com/atlassian-account/docs/manage-api-tokens-for-your-atlassian-account/)
Integrating with BrowserStack
1.	From the Testsigma dashboard navigate to Settings > Plugins > Bug Reporting tab. All available bug-reporting plug-ins appear.
2.	Click Disable from the Jira tile. Jira Details pop-up appears.
3.	Enter the JIRA account URL, username, and API key, and re-enter the API key.
4.	Click Create. The Jira integration with Testsigma completes.
In this example, the prerequisites have an unordered list. So the users can fulfill the requirements at their own convenience. Integrating with BrowserStack has an ordered list. So the users have to complete step one to move to step two.
•	Rewrite the following paragraph
A growing number of enterprises are using the public internet and cloud-based services like web hosting and content delivery networks (CDNs) to deliver the front-end customer experience and the back-end processing and functions. Having seen the value created with public-facing apps, many enterprises are migrating their internal data center infrastructure and business applications to public and private clouds, emphasizing the importance of private connections to cloud services. Read this executive brief to learn the advantages of utilizing private connections to the cloud.
•	Multiple Choice Questions
Highlight the correct answer.
1. What is an SME?
A	Refers to an expert in a subject domain
B	Stands for "Support for More" and refers to the increasing need for docs for a product over time as the user base and business goals expand
C	Engineers specialized in enterprise management
2. What does "Every page is page one" mean?
A	Making every page understandable regardless of the user’s entry point
B	A parallel to the "Day One" idea but applied to docs, suggesting that each page is an entry point to abroad expanse of information
C	An approach to structuring all content into a single page such that scrolling down loads another page and another page indefinitely
D	An approach to writing docs such that each page has the same beginning structure as the first page, providing docs with a consistent, coherent access pattern
3. What is the curse of knowledge?
A	Communicating too much knowledge in documentation (overwhelming the user with too many details, sidebars, footnotes, etc.) such that the core information gets lost or diluted
B	The inability for experts to simplify and articulate concepts in ways others can understand
C	The lack of actionable and insightful procedures from a dump of knowledge details
D	The baggage from previous experiences that distorts one's experience of the current product
4. What is JIRA?
A	A process for structuring tech docs based on four persona types
B	A ticketing program for managing tasks
C	An open-source tool used for screenshots
D	A standard for API language based on Java
5. What is a CMS?
A	An industry-based exam that tests knowledge of content within multiple systems
B	A system for storing and managing information assets, including metadata, versioning, and content re-use
C	A system for storing certificates for documentation management servers
D	A tool for extracting the metadata from content by analyzing common components
6. What is Scrum?
A	A framework for prioritizing tasks based on competing incentives within small teams
B	A framework for prioritizing documentation tasks based on different user profiles and demographics
C	The trim from a layout that defines the gutters and margins for a document
D	A process framework that engineers often follow for software development that consists of sprints (e.g., two-week durations of work) and frequent customer check-ins
7. Which is correct: "Log in to the site" or "Login to the site"?
A	Neither is correct -- it should be "Log into the site"
B	All are acceptable
C	Login to the site
D	Log in to the site
8. What's the difference between "setup" and "set up"?
A	"Setup" is a noun, "set up" is a verb
B	"Setup" is the American spelling, "set up" is the British spelling
C	"Set up" is a noun, "setup" is a verb
D	'"Set up" refers to a kind of unexpected ambush, whereas "setup" refers to position
•	Edit and comment on the following topic. How can it be improved?
Cluster settings
When you create or attach clusters to Hitachi Kubernetes Service, you set identifying properties for the clusters. You can edit the cluster name, environment and other settings on the Cluster Settings page.
Worker Node Address
After the clusters attach to Hitachi Kubernetes Service, the API server needs access to the cloud-coordinator deployment that automatically launches on each cluster. If your cluster does not support LoadBalancer type services, then the cloud-coordinator deployment is required on the ExternalIP of the node running this pod and the NodePort of the service.

The Worker Node Address is a fallback if the API server cannot access the cloud-coordinator via an external cloud load balancer. So, you can set this cluster property if the cloud provider does not support external load balancers such as AWS ELBs. The scheme (http:// and https://) is optional. Do not enter a port value, as the application automatically identifies the NodePort used to route this service.
How to Update Settings of a Cluster?
1.	Go to the Cluster page > click a cluster > select Settings from the left navigation bar. Cluster Settings page appears.
2.	Click EDIT and update the cluster settings:
o	Update the cluster name and environment.
Note: The cluster name and environment update does not cause any service disruption.
o	Update the API server address in the Server Address. After updating the server address, a brief outage may occur until the Hitachi Kubernetes Service establishes a connection to the updated API Server.
o	Update the worker node address. Refer to the [Worker Node Address](https://github.com/GIT-SujitSwain/Writing/wiki/_new#_Worker_Node_Address) for more details.
3.	Click OK.